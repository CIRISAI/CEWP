# Twin package `nat`: joint reachability model

Code: `crates/cewp-sim/src/reach.rs` (`cewp_sim::reach`). CLI: `cewp-cli nat [SEED]`.
Review item answered: REVIEW.md section 3 item 2, "Model actual residential NAT distributions".

## 1. What the micro tier has today (checked against the code)

`crates/cewp-sim/src/micro.rs` `PARAM_SPECS` rows 0 to 3, used in `MicroWorld::build`
(household router draw), `go_out_with` (cellular), `punch_possible` and `settle_punches`:

| parameter | default | class in code | what the code does with it |
|---|---|---|---|
| `reach_home_share` | 0.40 | FRONTIER | a household router is `Public` or `Punchable` with this share, else `Hard` |
| `public_listener_share` | 0.30 | MODEL | of those, `Public` (12 % of routers); the rest `Punchable` (28 %) |
| `cellular_punchable_share` | 0.15 | FRONTIER | a phone on cellular is punchable, drawn per network move; never public |
| `punch_success_eim_pair` (was `punch_success_share` 0.90 FRONTIER) | 1.0 | SOURCED (MEASURED, section 2.3) | a punch between two punchable (EIM) ends works, drawn once per pair and network epoch |

The review's four numbers were right when it was written; the fourth is now the measured rate of
section 2.3 (2026-12-08), and the joint model keys it per pairing. Two things it does not say:

- Every draw is independent: each dwelling draws its own router from its own stream, each
  cellular attachment draws on its own, so two neighbours on one ISP or two phones on one carrier
  are unrelated. A `Hard` end never gets a direct path except LAN or a public listener on the
  other side.
- `reach_home_share` means three different things in the repo. In `micro.rs` it is "public or
  punchable IPv4 router". In `workload.rs` (`RegimeParameters`) its doc says "IPv6 + PCP/UPnP".
  In `examples/scale_model.rs` it is "IPv6 or punched UDP path", anchored to IPv6 capability
  statistics. The planetary kernel (`kernel-wasm` `direct_nat_pm`) uses it as a per-pair direct
  probability. This package keeps the micro meaning (an IPv4 class of the router) and models
  IPv6 as a separate, pairwise mechanism.

## 2. The model

### 2.1 Structure (correlation is structural)

1. **Access network** (`AccessNet { id, tech, region }`, the resolved form of the `topology`
   package's `NetLabel`; adapter in `reach/topo.rs`, section 9.1). `NetBehaviour` is drawn once from the network id: CGN or not, and the CGN's
   RFC 4787 mapping, filtering and hairpinning; the router the ISP ships (mapping, filtering,
   hairpinning, UPnP); IPv6 deployed or not and its firewall policy. Every home on the ISP and
   every phone on the carrier inherits it.
2. **Home** (`ReachModel::home`): its own router instead of the ISP's (`own_router_share`), a
   second NAT (`double_nat_share`), a hand-forwarded port (only on a public IPv4 address: no CGN,
   no double NAT), IPv6 on or off. NAT layers compose: the more restrictive mapping and filtering
   win; hairpinning is the outer layer's.
3. **Phone**: on home Wi-Fi it is behind the home's router (client-only); on cellular behind the
   carrier's CGN (a carrier with no CGN gives a public address behind a stateful firewall).
4. **Region** (V4Rich / V4Scarce) moves the fixed-line CGN share; **technology** moves CGN share
   (cable lower, fibre higher) and IPv6 deployment.

The micro class of an endpoint is derived, not drawn: `Public` = forwarded port on a public IPv4
address and not client-only; `Punchable` = the composed NAT stack maps endpoint-independently;
`Hard` = neither.

### 2.2 The pair rule (`direct_path`)

Inputs: both endpoints, whether they share a LAN, and whether they may punch (a facilitator
answers, both on edge v44+, and they are room peers or consented contacts). Output: mechanism
and probability. Order and derivation:

| mechanism | when | p | source |
|---|---|---|---|
| LAN | same household network | 1 | micro `unpunched_direct` (AutoInterface) |
| public listener | either end has a forwarded IPv4 port and is not client-only | 1 | edge `NodeMode::binds_listener` (`src/edge.rs`); one hop: `link_is_forwarded` (`src/transport/reticulum.rs:534`) |
| port mapped | counterfactual only (`port_mapping_client` = 1) | 1 | no UPnP/PCP/NAT-PMP client in edge `src/transport` at 8e46165 or leviculum `src` at v0.34.0+ciris.3 (git grep: none) |
| IPv6 punch | both ends global IPv6 behind open or stateful firewalls | `ipv6_punch_success` (1.0) | leviculum `bind_session_socket` (dual-stack), `host_candidates`, `same_nat_alternates` (global v6 always a candidate) |
| hole punch | both ends EIM (any filtering), or two EDM ends on a "plain" cell of leviculum's pair table | `punch_success_eim_traverse` (1.0) for two EIM ends; `punch_success_plain_edm` (0.82, MODEL) for two EDM ends | leviculum `direct_link::punch`: punches the reflexive address learned from one facilitator over the same socket; `natcracker.md` rev (R3b) / plain (R4) |
| peer-reflexive punch | one EIM end, the other EDM, on a rev or plain cell (the EIM end's filter admits the new port, or the EDM end's filter is EIF) | `punch_success_eim_traverse` (1.0) | leviculum `punch`: a punch heard from an unadvertised address is acked and punched (`PEER_REFLEXIVE_MAX`); two-sided check: an address must be acked and heard |
| port prediction | a "pred" cell (EIM/APDF x sequential EDM/ADF or APDF) or a "predAB" cell (sequential EDM/ADF x sequential EDM/ADF or APDF) | `punch_success_eim_traverse` (1.0) for pred; `punch_success_pred_both_seq` (0.15, FRONTIER) for predAB | STRATEGY.md R6, R6b (`predict_ports`, step at most 64) |
| birthday spray | a "bday" cell (EIM/APDF x random EDM/ADF or APDF) | `punch_success_one_random_edm` (0.999, MODEL) | STRATEGY.md row R7, caps D8: 256 sockets x 1,750 knocks |
| (no path) | a "none" cell: sequential/APDF x sequential/APDF, sequential/ADF or APDF x random/ADF or APDF, random/ADF or APDF x random/ADF or APDF | 0: relayed | STRATEGY.md R8; edge relays the pair (CIRISEdge#1024) |
| relay | anything else | 0 | |

Further derived rules:
- **The technique is leviculum's pair table** (2026-12-08 ruling; `docs/direct_link/natcracker.md`
  on design/punch-strategy at 7588f161a, 45 unordered pairs of 9 classes, carried verbatim in
  `reach::PAIR_TABLE` and checked complete and symmetric by a test). An end's class is its
  composed mapping (EIM, or EDM sequential / port-preserving, or EDM random) and its composed
  filtering (EIF, ADF, APDF); a mapped punch socket (counterfactual) counts as EIM/EIF. The rate
  is the cell's: section 2.3.
- **`port_prediction` = 0 restores the earlier rule** (before leviculum's strategy): two EIM ends,
  or one EIM end whose filter admits the new port (EIF or ADF), punch; nothing else does.
  `peer_reflexive` = 0 relays the one-EIM rev and plain cells.
- **Two ends behind one CGN** need the CGN to hairpin for an IPv4 punch.
- **No facilitator, or not room peers: no punch.** Edge `DirectLinksConfig::proposes`
  (proposing needs a facilitator) and `accepts_direct` (`DirectAccept::RoomPeers`).
- **IPv6 listener** is off: edge's documented default `listen_addr` is `0.0.0.0:4242`
  (`src/ffi/pyo3.rs:7002`), IPv4. `ipv6_listener` = 1 is the counterfactual.
- **"One-sided punch" is not a mechanism.** In edge's own history it names a failure (one side
  moved the link, leviculum#89, the 2026-10-31 incident). Since the two-sided commit it ends as a
  failed attempt, inside the per-pairing rates.

### 2.3 Calibration (DERIVED)

`ReachModel::new` solves three shares so the class marginals at the defaults equal the micro
defaults exactly (tested to 1e-9 by exact enumeration, and by sampling):

- `port_forward_share` = public share / P(no CGN, no double NAT) (closed form);
- `router_eim_share` by bisection on P(not public, composed stack EIM) = 0.28;
- `cell_cgn_eim_share` = (0.15 - (1 - `cell_cgnat_share`)) / `cell_cgnat_share`.

**Per-pairing punch rates (2026-12-08; replaces the single `punch_success_share` 0.90).** A
rate is a per-attempt success, applied to every punch the NAT pair allows, set by the cell of
leviculum's pair table the two ends fall in (section 2.2). Each end's composed stack is random
when any of its non-EIM layers allocates at random (MODEL); the shares are Richter et al. 2016
via leviculum `docs/direct_link/SURVEY.md`.

| cells of the pair table | rate | class | evidence |
|---|---|---|---|
| an EIM end, and the table says the pair traverses by reversal, plain punch or prediction | 1.0 | MEASURED | 18/18 EIM controls, 9/9 and 4/4 port-prediction runs, 8/8 cross-NAT (edge v44); n about 39 attempts; CI runners through a facilitator, 2026-11-06 and 2026-11-21/22. Every measured attempt had an EIM end |
| birthday spray (EIM/APDF x random EDM with ADF or APDF) | 0.999 | MODEL | the shipped caps, 256 sockets x 1,750 knocks over 64,512 ports (leviculum `docs/direct_link/STRATEGY.md` R7, D8; `natcracker.md`). MEASURED beside it: 0.75 at 128 sockets (9/12, 2026-11-22). A live 256-socket run is pending; `punch_success_one_random_edm` is the one value to update |
| plain punch between two EDM ends (one EIF end; the table's "high") | 0.82 | MODEL | STRATEGY.md R4: UDP punching 82 % (Ford 2005). Sequential EDM was never measured as a class |
| two-sided prediction, sequential/ADF x sequential/ADF or APDF (the table's "low") | 0.15 | FRONTIER | STRATEGY.md R6b: NATCracker says success "drops significantly", no number; 0.15 stands in from Keller 2022's 14-17.5 % for random x progressing; STRATEGY.md asks for a 30-attempt witness |
| no path ("none"; the table's "-" and "negligible") | 0 | DERIVED | STRATEGY.md R8: no direct path, the link handed to CIRISEdge#1024 |
| IPv6 punch (no translation) | 1.0 | MODEL | the EIM rate applied; not measured over IPv6 |

The measured runs are CI runners, not the fleet's NAT mix: the rate is MEASURED for the EIM
cells, and the fleet's punch success still rests on the MODEL allocation shares and the two
MODEL / FRONTIER EDM x EDM rates. Two punchable ends on different networks with IPv6 off punch
at exactly 1.0 (tested).
A target the structure cannot reach (for example a cellular punchable share below the share of
carriers without CGN) is refused, not clamped.

## 3. Parameters

| parameter | default | class | source / why |
|---|---|---|---|
| `reach_home_share` | 0.40 | FRONTIER | micro P0 / FSD 4.4 Expected regime: home routers that are public or punchable over IPv4. Calibration target |
| `public_listener_share` | 0.30 | MODEL | micro P1: of reachable home routers, the share with an inbound IPv4 listener. Calibration target |
| `cellular_punchable_share` | 0.15 | FRONTIER | micro P2: cellular attachments whose NAT maps endpoint-independently. Calibration target |
| `punch_success_eim_traverse` | 1.0 | MEASURED | pair-table cells with an EIM end that traverse (rev, plain, pred); 18/18 EIM controls, 9/9 and 4/4 prediction runs, 8/8 cross-NAT, about 39 attempts on CI runners (section 2.3); micro P3 `punch_success_eim_pair` restates it |
| `punch_success_one_random_edm` | 0.999 | MODEL | the table's bday cells: birthday spray at the shipped caps (256 x 1,750); MEASURED 0.75 at 128 sockets (9/12); the 256-socket run is pending |
| `punch_success_plain_edm` | 0.82 | MODEL | the table's plain cells between two EDM ends ("high"): Ford 2005's 82 % (STRATEGY.md R4) |
| `punch_success_pred_both_seq` | 0.15 | FRONTIER | the table's predAB cells ("low", STRATEGY.md R6b); no number in the literature; stands in from Keller 2022's 14-17.5 % |
| `ipv6_punch_success` | 1.0 | MODEL | no translation, so the EIM rate; not measured over IPv6 |
| `router_random_alloc_share` | 0.356 | MODEL | non-EIM home routers allocating at random; Richter et al. 2016 non-cellular (random 35.6 % / sequential 22.2 % / preservation 41.2 %), borrowed for routers |
| `cgn_random_alloc_share` | 0.356 | MODEL | non-EIM fixed-line CGNs allocating at random; Richter et al. 2016 non-cellular |
| `cell_random_alloc_share` | 0.447 | MODEL | non-EIM carrier CGNs allocating at random; Richter et al. 2016 cellular (random 44.7 % / sequential 26.0 % / preservation 27.9 %) |
| `port_prediction` | 1.0 | DERIVED | 1: leviculum's strategy (STRATEGY.md R4 to R7): prediction, the spray, and plain punches between two EDM ends where the table allows. 0 = the earlier rule (two non-EIM ends never punch) |
| `fixed_cable_share` | 0.30 | MODEL | home-weighted share of fixed access on cable; kind of source: national / OECD broadband subscription statistics by technology (varies widely by country) |
| `fixed_fibre_share` | 0.40 | MODEL | home-weighted share on fibre (DSL takes the rest); same kind of source |
| `cell_5g_share` | 0.40 | MODEL | share of cellular attachments on 5G (rest 4G); kind of source: operator and industry subscription reports |
| `region_v4_scarce_share` | 0.50 | MODEL | home-weighted share in regions whose ISPs got little IPv4 before registry exhaustion; reasoning, no dataset |
| `fixed_cgnat_rich` | 0.10 | MODEL | fixed-line CGN share where IPv4 is plentiful; kind of source: academic CGN measurement studies (P2P DHT and Netalyzr-style vantage points) found fixed-line CGN in a minority of networks, growing |
| `fixed_cgnat_scarce` | 0.40 | MODEL | fixed-line CGN share where IPv4 is scarce; same kind of source, which found CGN far more common in late-allocation regions |
| `cable_cgnat_mult` | 0.5 | MODEL | cable incumbents hold older, larger IPv4 allocations (reasoning, not a measurement) |
| `fibre_cgnat_mult` | 1.5 | MODEL | new fibre entrants hold little IPv4 (reasoning, not a measurement) |
| `cgn_eim_share` | 0.70 | MODEL | fixed-line CGNs with endpoint-independent mapping: RFC 6888 REQ-1 requires RFC 4787 REQ-1; CGN measurement studies found most but not all comply |
| `cgn_filter_eif` | 0.10 | MODEL | CGN filtering endpoint-independent (RFC 4787 sec. 5) |
| `cgn_filter_adf` | 0.30 | MODEL | CGN filtering address-dependent (the rest address-and-port-dependent) |
| `cgn_hairpin_share` | 0.70 | MODEL | CGNs that hairpin (RFC 6888 REQ-9 requires it); compliance incomplete, no number |
| `router_filter_eif` | 0.15 | MODEL | home-router filtering endpoint-independent; kind of source: NAT-type classification in P2P / VoIP / game-console STUN surveys, where port-restricted cone is the most common |
| `router_filter_adf` | 0.30 | MODEL | home-router filtering address-dependent (rest address-and-port-dependent); same kind of source |
| `router_hairpin_share` | 0.60 | MODEL | home routers that hairpin (leviculum session.rs: 'many home routers do not') |
| `router_upnp_share` | 0.60 | MODEL | home routers with UPnP-IGD or PCP on (moot while edge has no client) |
| `own_router_share` | 0.30 | MODEL | homes running their own router instead of the ISP's; reasoning |
| `double_nat_share` | 0.10 | MODEL | homes behind two NATs (ISP gateway in router mode plus their own); kind of source: home-network measurement (Netalyzr-era) reported a minority |
| `fixed_v6_cable` | 0.65 | MODEL | cable ISPs with IPv6 deployed; kind of source: public IPv6 adoption dashboards (search-engine and RIR measurement) put user IPv6 capability near 40-50 % globally, uneven by network |
| `fixed_v6_fibre` | 0.55 | MODEL | fibre ISPs with IPv6 deployed; same kind of source |
| `fixed_v6_dsl` | 0.30 | MODEL | DSL ISPs with IPv6 deployed; same kind of source |
| `home_v6_enabled_share` | 0.85 | MODEL | on a v6 ISP, homes whose router hands out global IPv6; reasoning |
| `fixed_v6_fw_open` | 0.05 | FRONTIER | home IPv6 with no inbound firewall; RFC 6092 recommends a stateful default; no number |
| `fixed_v6_fw_blocked` | 0.10 | FRONTIER | home IPv6 firewall that defeats a simultaneous UDP send; no number |
| `cell_cgnat_share` | 0.95 | MODEL | cellular attachments behind CGN; kind of source: CGN measurement studies found CGN in nearly every cellular network |
| `cell_filter_eif` | 0.05 | MODEL | carrier CGN filtering endpoint-independent; reasoning |
| `cell_filter_adf` | 0.15 | MODEL | carrier CGN filtering address-dependent (rest address-and-port-dependent); reasoning |
| `cell_hairpin_share` | 0.50 | FRONTIER | carrier CGNs that hairpin between two subscribers; no number |
| `cell_v6_4g` | 0.55 | MODEL | 4G carriers with IPv6 deployed; kind of source: operator IPv6 deployment statistics, where large mobile networks are among the most IPv6-heavy |
| `cell_v6_5g` | 0.75 | MODEL | 5G carriers with IPv6 deployed; same kind of source |
| `cell_v6_fw_blocked` | 0.30 | FRONTIER | carriers whose IPv6 firewall drops subscriber-to-subscriber UDP even on a simultaneous send; no number |
| `family_same_carrier_share` | 0.80 | MODEL | a household's phones on one carrier (family plans); reasoning |
| `phone_wifi_share` | 0.65 | MODEL | micro P7: phone on Wi-Fi vs cellular |
| `port_mapping_client` | 0.0 | DERIVED | 0: no UPnP / PCP / NAT-PMP client in edge 8e46165 src/transport or leviculum v0.34.0+ciris.3 src (git grep: absent; leviculum#101). 1 = counterfactual |
| `ipv6_candidates` | 1.0 | DERIVED | 1: leviculum same_nat_alternates always punches the peer's global IPv6 host candidate on the dual-stack session socket (bind_session_socket, host_candidates). 0 = IPv4 only |
| `peer_reflexive` | 1.0 | DERIVED | 1: leviculum direct_link::punch acks and punches the address a punch came from (PEER_REFLEXIVE_MAX = 4). 0 = advertised addresses only |
| `ipv6_listener` | 0.0 | DERIVED | 0: edge's documented listen_addr default is 0.0.0.0:4242 (src/ffi/pyo3.rs:7002), IPv4 only. 1 = counterfactual: a home with no IPv6 firewall is dialled over IPv6 |
| `port_mapping_punch` | 0.0 | DERIVED | with `port_mapping_client` = 1 only: 1 = each device behind a mapping-capable router also maps its punch socket (EIM, EIF); 0 = the listener only. Counterfactual, splits the gain (section 10) |

Solved at the defaults (DERIVED, `ReachModel::new`): `port_forward_share` 0.1808,
`router_eim_share` 0.3764, `cell_cgn_eim_share` 0.1053.

Fixed in code, MODEL: a non-EIM mapping is address-dependent 30 % / address-and-port-dependent
70 % (the pair rule treats both alike); a random allocator counts only behind a non-EIM mapping,
and the Adversarial regime sets every allocation share to 1 ("hard" CGNAT is a random allocator); world shape (`WorldShape::default`: 8 streets of 60
households per metro, 6 ISPs per metro, 1 to 3 serving a street, 3 carriers, skewed market
shares); 1 to 4 phones per household; pair mix family 0.65 / community 0.30 / other 0.05
(micro `family_share`, `community_share`).

RESULTS_PLACEHOLDER

## 4. Results (`cewp-cli nat 1`; every number MODEL: computed from MODEL/FRONTIER inputs)

**Direct-path probability by access pair**, room peers, facilitator up, ends on different
networks (4,000 pairs a cell; a fixed end is a home whose node listens if it can, a cellular end
a client-only phone):

Regenerated 2026-12-08 under leviculum's pair table and its per-cell rates (sections 2.2, 2.3).
The figures before it (single `punch_success_share` 0.90, no port prediction) are kept in
brackets where they move.

| | cable | fibre | dsl | 4g | 5g |
|---|---|---|---|---|---|
| cable | 0.81 | 0.75 | 0.75 | 0.67 | 0.70 |
| fibre | 0.76 | 0.73 | 0.72 | 0.61 | 0.63 |
| dsl | 0.76 | 0.71 | 0.72 | 0.60 | 0.62 |
| 4g | 0.66 | 0.61 | 0.59 | 0.43 | 0.47 |
| 5g | 0.69 | 0.64 | 0.61 | 0.47 | 0.54 |

(Before: 0.16 to 0.58; 4g x 4g 0.16.) Same network (one ISP or one carrier): cable 0.79, fibre
0.69, DSL 0.66, 4G 0.44, 5G 0.58 (before 0.66, 0.54, 0.51, 0.39, 0.52). On one network the
CGN's hairpin still gates an IPv4 punch.

Mechanism mix over the matrix cells: public listener 0.14, IPv6 punch 0.15, hole punch 0.10,
peer-reflexive punch 0.10, port prediction 0.14, birthday spray 0.07, relay 0.30 (before: relay
0.58, no prediction or spray).

**Against the micro rule, by class pair** (same endpoints): public x any 1.00 (same);
punchable x punchable 1.00 (same, by calibration; before 0.90); punchable x hard **1.00** (micro 0;
before 0.37: a punchable end is EIM, and the table has no no-path cell with an EIM end);
hard x hard **0.28** (micro 0; before 0.16). Hard x hard is two EDM ends, or EIM ends behind a
CGN that will not hairpin: the table relays many of those pairs and gives the rest the MODEL 0.82
or the FRONTIER 0.15.

**Relay share** (share of pairs needing a forwarder; family 0.65 / community 0.30 / other 0.05;
256 metros of 8 streets x 60 households; mean (standard error) [p10, p90] across metros):

| regime (FSD 4.4) | correlated | independent, same marginals | delta (se) | before (correlated) |
|---|---|---|---|---|
| Optimistic (reach 0.65) | 0.148 (0.005) [0.07, 0.27] | 0.135 (0.001) [0.12, 0.15] | +0.013 (0.005) | 0.288 [0.17, 0.43] |
| Expected (0.40) | **0.293** (0.007) [0.16, 0.46] | 0.272 (0.001) [0.25, 0.29] | +0.021 (0.007) | 0.437 [0.31, 0.55] |
| Pessimistic (0.15) | 0.474 (0.006) [0.35, 0.58] | 0.456 (0.001) [0.44, 0.48] | +0.018 (0.006) | 0.585 [0.52, 0.64] |
| Adversarial (0) | 0.625 (0.004) [0.56, 0.66] | 0.615 (0.001) [0.60, 0.63] | +0.010 (0.004) | 0.653 |

(Adversarial is not 1: family pairs on one household LAN stay direct. It makes every allocator
random; two random EDM ends with one EIF filter now take the table's plain punch, so it drops
0.03.)

Direct share is one minus these: Expected 0.707, was 0.563. The Expected relay share 0.293 is
the single figure: it replaces the 0.119 to 0.417 bound this page carried while the rate was
keyed on allocation alone.

Decomposition at Expected, correlated: the micro rule on the same worlds gives 0.565; IPv6
candidates off gives 0.364; port prediction and spray off (the earlier rule at the new rates)
gives 0.417, so the rate change alone (0.90 to 1.0) moves the share by 0.020 (0.437 to 0.417)
and leviculum's strategy by 0.124 (0.417 to 0.293); IPv6, peer-reflexive and prediction all off
gives 0.571, close to the micro rule (the comparability check).

**Per street** (community pairs, every cross-household pair of a street, 256 streets):
correlated mean 0.369, p10 0.085, p50 0.327, p90 0.729; independent mean 0.344, p10 0.272, p50
0.341, p90 0.413 (before: correlated mean 0.60, p10 0.31, p50 0.60, p90 0.88; independent 0.65,
0.58, 0.65, 0.73). Community pairs alone (Expected): correlated 0.381 [0.18, 0.62].

**The finding (MODEL).** Correlation still widens the spread more than it moves the mean
(Expected: +0.021 on the mean; the metro p10-p90 band grows from 0.04 to 0.30 wide, the street
band from 0.14 to 0.64). The median street relays about one community pair in three; the p90
street, served by CGNs that allocate at random and filter strictly, nearly three in four. The
mean is still the wrong summary for seat or relay sizing. Correlation RAISES the mean, where
before it lowered it slightly: random allocators shared on one network relay together. This
depends on the MODEL world shape and on the MODEL allocation shares (Richter et al., per AS,
borrowed for home routers), and should be re-run on the `topology` package's AS graph.

**The second finding (MODEL).** The joint model's Expected relay share (0.293) is 0.27 below the
micro rule's on the same endpoints (0.565). The gap is IPv6 host candidates, the peer-reflexive
punch, and leviculum's strategy (0.12 of it). The micro tier, which punches only between two
punchable ends, over-counts relayed pairs by about two times at its own defaults.

**How far to trust it (inference).** Three inputs carry it. The allocation shares are a borrowed
per-AS survey, not a fleet number. The filtering of each layer is MODEL. And two of the table's
rates are not measured: 0.82 for plain punches between two EDM ends (Ford 2005, all NATs) and
0.15 for two-sided prediction (FRONTIER, no number exists). Setting both to 1.0 or both to 0 moves
the Expected share by the share of pairs on those cells; the fleet counters (section 5, A1 to
A3) are what settle it.

**Calibration tension (inference).** Hitting 28 % punchable homes with this structure needs only
38 % of home routers to map endpoint-independently (`router_eim_share` 0.376). NAT-type surveys
of consumer routers generally report a majority as cone (EIM) NATs; if that holds for CIRIS
homes, today's `reach_home_share` 0.40 is pessimistic. Only B1 with F1 of section 5 can settle it.

## 5. Fleet-measurement request (to be put to the server project)

Goal: turn the MODEL shares above into MEASURED ones without any per-device row or identifier
leaving production. Every item is a **count summed over the fleet per day**, keyed only by the
coarse buckets named, reported only where a bucket holds at least k nodes (k chosen by the
server session; buckets under k are merged or dropped). No node id, key id, IP address, port,
ASN, carrier name, place or timestamp finer than the day. Each node computes its buckets about
itself, locally, from what it already sees.

Coarse buckets a node can compute about itself:
- `access`: `fixed` (Wi-Fi / Ethernet) or `cellular` (OS network type). Cable / fibre / DSL and
  4G / 5G are NOT knowable on the device reliably and stay MODEL unless the OS reports them.
- `v6`: has a global IPv6 address (leviculum `host_candidates` already computes this).
- `nat_public`: its reflexive IPv4 address (from the facilitator probe) equals its interface
  address (no NAT).
- `cgn_hint`: its interface or (where visible) router WAN address is in 100.64.0.0/10 (RFC 6598)
  or the reflexive address differs from a UPnP-reported external address. Only a hint.
- `mapping`: `eim` / `non_eim` / `unknown` - knowable only if the probe reaches TWO facilitator
  addresses and compares the reflexive ports (RFC 5780 style). Edge probes one facilitator today
  (`DirectLinksConfig::facilitator`), so this needs a second facilitator address on the seat:
  a feature request, not a counter (F1 below).

The request comes in two lists. List A is what edge ALREADY counts at 8e46165 (every symbol
read with `git show 8e46165:src/observability.rs`); it can be summed over the fleet today with
no edge change, only no bucket key. List B is new edge work, to file as an edge issue after the
v45 tag. Two items of B are features rather than counters and are marked **FEATURE**.

### List A: counters edge already exports at 8e46165 (fleet sums, no bucket key)

| # | what | symbol (`src/observability.rs` at 8e46165) | replaces / checks |
|---|---|---|---|
| A1 | direct-link proposals made | `EdgeMetrics::direct_link` label `DIRECT_LINK_PROPOSED` | denominator of every rate below |
| A2 | proposals that ended with a direct path | `DIRECT_LINK_ESTABLISHED` (same map) | fleet direct share of room-peer pairs: this model's output (`1 - relay share` over proposing pairs) |
| A3 | punches that never got through (symmetric NAT, firewall, no route) | `DIRECT_LINK_FAILED_PUNCH` | with A2, the fleet punch failure rate; checks the per-pairing rates against the model's mix of random-allocation pairings |
| A4 | the facilitator did not answer this node's probe | `DIRECT_LINK_FAILED_PROBE` | UDP-blocked networks (not modelled, section 7) |
| A5 | other endings | `DIRECT_LINK_FAILED_TIMEOUT`, `_FAILED_REJECTED`, `_FAILED_GLARE`, `_FAILED_HELD`, `_FAILED_INTERFACE_LOST`, `_FAILED_PEER_FELL_BACK`, `DIRECT_LINK_LOST` | separates NAT failures (A3) from timing and mobility ones the model does not have |
| A6 | proposals not made for want of a facilitator | `DIRECT_LINK_OFF_NO_FACILITATOR` (same map) | `PairCtx::may_punch` false share |
| A7 | peers with a direct path now | `EdgeMetrics::direct_links_active` (gauge, read as `direct_links_active()`) | held mappings (energy hook) at the fleet level |
| A8 | links left unshaped because a forwarder carries them | `EdgeMetrics::link_shaping` label `LINK_SHAPING_FORWARDED` (`link_shaping_unshaped:forwarded`) | a lower bound on forwarded identity links (shaped tier only; not A/V legs) |
| A9 | dead punched links moved back to the relayed path | `EdgeMetrics::link_stall` label `LINK_STALL_RETIRED_DIRECT` | punched paths that do not survive (NAT mapping timeout; not modelled) |

A1 to A6 are labels of one map, `EdgeMetrics::direct_link`; A1 to A3 alone give a fleet-level
check of this model's direct share for proposing pairs. They cannot split it by access class,
NAT behaviour or mechanism: that needs List B.

### List B: new edge work

Each is a daily fleet sum, keyed by the self-computed buckets above, under the k-threshold.

| # | counter | key | replaces |
|---|---|---|---|
| B1 | nodes seen | access x v6 x nat_public x cgn_hint (x mapping once F1 exists) | `cell_cgnat_share`, `fixed_cgnat_*` (as a hint), `fixed_v6_*` / `cell_v6_*` (by access only), the class marginals (`reach_home_share`, `cellular_punchable_share`) once `mapping` exists |
| B2 | nodes with any unsolicited inbound dial in the day | access x v6 | `public_listener_share` (and so `port_forward_share`); no inbound-dial counter exists at 8e46165 |
| B3 | the List A `direct_link` labels A1 to A5, bucketed | own access x own v6 x peer v6 x label | the access-pair matrix of section 4 (own side only without F2) |
| B4 | established direct links by winning candidate | own access x candidate (`v4_advertised`, `v4_peer_reflexive`, `v6`, `same_nat_host`) | the mechanism mix: IPv6 punch, hole punch and peer-reflexive punch apart (leviculum `Punched.peer` vs the target list) |
| B5 | proposals between two ends reporting the same public IPv4 | own access x outcome | `cgn_hairpin_share`, `cell_hairpin_share`, `router_hairpin_share` |
| B6 | proposals where both ends had global IPv6, by whether the v6 candidate was acked | own access x acked | `fixed_v6_fw_blocked`, `cell_v6_fw_blocked` |
| B7 | room-peer sends by link kind | own access x (`one_hop`, `forwarded`) via `link_is_forwarded` (`src/transport/reticulum.rs:534`) | the relay share itself, for A/V legs too (A8 covers shaped identity links only) |
| B8 | facilitator probes answered / not, per node rather than per proposal | own access | UDP-blocked share by access (A4 counts per proposal, unbucketed) |
| F1 | **FEATURE**: a second facilitator address on the seat, so a node compares its reflexive port across two destinations (RFC 5780 style) | gives the `mapping` bucket | `router_eim_share`, `cgn_eim_share`, `cell_cgn_eim_share`: the calibrated core of this model |
| F2 | **FEATURE**: 2 bits of the peer's access class in the direct-link REQUEST/ACCEPT (a wire change; the rns-rs DirectLink protocol is shared) | peer access on B3/B4 | the access-pair matrix itself; if refused, B3/B4 on own class still identify the marginals and the pair matrix stays MODEL |

## 6. What a real dataset would replace

No dataset was downloaded. Candidates, each needing approval as a new dataset (name, what it would
replace; licence and size to be checked on the provider's page before asking):
- A CGN / NAT-behaviour measurement corpus (academic CGN detection studies, STUN-survey data) -
  would replace `fixed_cgnat_*`, `cgn_*`, `router_filter_*`, `cell_*` filter shares.
- Per-network IPv6 deployment statistics (public IPv6 adoption measurement by network) - would
  replace `fixed_v6_*`, `cell_v6_*` and, with the `topology` package's ASes, give each access
  network its own IPv6 share instead of a per-technology draw.
- Fixed-broadband subscriptions by technology per country (OECD-style statistics) - would
  replace `fixed_cable_share`, `fixed_fibre_share` per region.
The loader seam is `ReachModel::network`: a dataset row per access network (CGN yes/no, mapping,
filtering, IPv6 share) would replace that one draw; nothing downstream changes.

## 7. Validity envelope: what the model cannot say

- It is calibrated, not measured: the class marginals are the micro defaults by construction.
  Every pair-level number is MODEL (or FRONTIER where a FRONTIER input dominates).
- TCP punching, UPnP/PCP and TURN-like relaying are absent because edge does not do them; if
  edge adds one, the rule table must change. Port prediction and the birthday spray are in
  (2026-12-08), by leviculum's pair table over both ends' allocation and filtering (section 2.2).
- Time is absent: a punch's outcome is a probability per attempt; NAT mapping timeouts, retries
  (`DIRECT_PUNCH_FAILED_BACKOFF` 1 h), network moves and the link's later death are micro's job.
- UDP-blocked networks (the facilitator probe never answers) and enterprise / campus networks
  are not modelled.
- Hairpinning is only modelled for two ends behind one CGN; two devices of one household off
  the LAN, and carrier-internal host candidates, are not.
- The world shape (ISPs per street, market skew) drives the dispersion result directly; it is
  MODEL and the `topology` package's real-AS shape should replace it.
- Tech below fixed/cellular (cable/fibre/DSL, 4G/5G) moves only CGN and IPv6 shares here; no
  source supports a per-technology NAT-behaviour difference beyond that.

## 8. Integration into the micro tier (not done; for `micro.rs`)

`reach.rs` does not touch `micro.rs`. The seam, smallest hunks:
1. `MicroWorld::build`, household router draw (the `u_reach` / `u_public` block): give each
   household its endpoint from topology's label, `ReachModel::endpoint_of(seed, &node_net[i],
   hi, phone, unmetered)` (section 9.1), store it on the household, and set `router`
   from `Endpoint::class()`. Monotone in the targets: the calibrated shares are thresholds on
   fixed per-network / per-home uniforms, so raising reach still adds routers without
   reshuffling.
2. `go_out_with`: replace `u_punch < cellular_punchable_share` with the node's carrier endpoint
   (`phone_on_carrier`), the same carrier for a household's phones with
   `family_same_carrier_share`.
3. `punch_possible` / `punch_would_succeed`: replace with
   `direct_path(a, b, ctx, &params).mechanism.is_punch()` and `punch_roll < p`. Until then micro
   punches only punchable x punchable, at `punch_success_eim_pair` 1.0, and so misses every
   punchable x hard and hard x hard pair the joint model punches (section 4).
4. `unpunched_direct`'s listener rule is unchanged (it is the same rule).
The page's `reach_home_share` slider keeps working: it is the calibration target.


## 9. Hooks (HOOKS.md) and the topology adapter

### 9.1 Topology adapter (`crates/cewp-sim/src/reach/topo.rs`)
`topology` (branch `twin/topology`, `crate::netgraph`) labels each micro node with
`NodeNet { home: NetLabel, cellular: Option<NetLabel> }`, `NetLabel { asn, role, metro, region }`.
It carries no access technology and no NAT attribute, by design. `ReachModel::resolve(seed,
&NetLabel)` turns a label into this model's `AccessNet`:

| label | resolves to | class |
|---|---|---|
| `asn` | `AccessNet::id`: one ASN is one network, so every household on it shares its CGN, ISP router, IPv6 and firewall draw | DERIVED |
| `AccessFixed` | Cable / Fibre / Dsl, drawn per ASN by the fixed-technology mix | MODEL |
| `AccessMobile` | Cell4g / Cell5g, drawn per ASN by `cell_5g_share` | MODEL |
| `Content` | `Resolved::Hosted`: a public listener, outside this model | DERIVED (micro's rule) |
| `Tier1`, `RegionalTransit`, `asn == 0` | `Resolved::Unknown`: the caller keeps micro's rule | - |
| `region` (9 page regions) | `RegionClass` V4Rich / V4Scarce, drawn once per region | MODEL |

`ReachModel::endpoint_of(seed, &NodeNet, household, phone, unmetered)` gives a node's endpoint
(home router; phone on Wi-Fi behind it; phone on its carrier off Wi-Fi). The netgraph types are
MIRRORED in `topo.rs` until `twin/topology` merges; on merge, the mirror block becomes one
`pub use crate::netgraph::{AsRole, Asn, MetroId, NetLabel, NodeNet};`. `World::generate` keeps its
own generated ISPs (ids 1..) for the metro experiments of section 4; those results are not yet
re-run on topology's graph. topology's `market_share_ppm` / `market_rank` are not used: CGN
likelihood does not follow carrier size in this model (an open question, not a finding).

### 9.2 Energy counters (`reach::hooks`, DERIVED counts, no time, no watts)
`realise` draws each pair's outcome once (seeded); `count` / `energy_counters` give per node
and per class (micro `HostKind::HomeNode`/`Laptop` = fixed endpoint, `HostKind::Phone` split by
Wi-Fi / carrier): pair-ends, direct, relayed (no direct path formed), punch attempts and
failures (a room-peer pair with no LAN and no listener attempts a punch whatever its NATs, as
edge proposes without knowing the NAT type), and held mappings (direct paths for which the node
keeps a NAT mapping or IPv6 pinhole open: both ends of a punched path, the NATed dialler of a
listener path). The model has no time: it counts held paths, not keepalives; attempts, not
probes (leviculum: at most `PUNCH_WINDOW` / `PUNCH_INTERVAL` = 10 s / 100 ms = 100 probes per
attempt; edge backs a failed pair off `DIRECT_PUNCH_FAILED_BACKOFF` 1 h). It does not choose the
forwarder of a relayed pair (micro's routing does), so relay work per forwarder is micro's to
count. No bytes, radio wake, signatures, storage or AS-hop events exist in this model.

One realised Expected metro (`cewp-cli nat 1`, seed 1, default shape, 400 community pairs; MODEL
world, DERIVED counts):

| class | nodes | pair-ends | direct | relayed | punch attempts (failed) | held mappings |
|---|---|---|---|---|---|---|
| fixed | 480 | 1671 | 1254 | 417 | 617 (227) | 404 |
| phone on Wi-Fi | 771 | 3036 | 2337 | 699 | 886 (323) | 578 |
| phone on carrier | 439 | 1717 | 1089 | 628 | 1467 (428) | 1089 |

Pairs by outcome: direct IPv6 659, direct listener 79, punched 337, relayed without attempt 383,
punch failed 489, LAN 1265 (leviculum's pair table; before: direct IPv6 584, punched 30, punch
failed 871). A phone on a carrier is an end of a relayed pair 37% of the time (628 / 1717; before
56%) and holds a mapping for every direct path it has (it never listens): 1,089 held mappings, up
from 754, which is the radio-awake cost the energy package will price.

### 9.3 Globe view (`reach::hooks`, layout agreed with the globe package)
Scenario: 3 streets x 12 households (about 130 devices), 4 ISPs (at most 2 per street), 3
carriers, correlated; every family pair, 120 community pairs, 30 others. All MODEL.
- `nat_view_nodes(seed) -> Vec<u32>`, stride 4: access class (0 fixed, 1 phone on Wi-Fi, 2 phone
  on carrier); NAT behaviour (0 public, 1/2/3 EIM / address-dependent / symmetric mapping, 4/5/6
  the same behind a CGN; to micro `RouterNat`: 0 = Public, 1 and 4 = Punchable, the rest Hard);
  IPv6 (0 none, 1 open, 2 stateful, 3 blocked); household index.
- `nat_view_node_pos(seed) -> Vec<f32>`, stride 2: x, y metres in a generated street frame.
- `nat_view_pairs(seed) -> Vec<u32>`, stride 3: a, b, outcome (0 direct IPv6, 1 direct listener,
  2 hole-punched, 3 relayed without attempt, 4 punch failed then relayed, 5 same LAN).
- `nat_view_joint(seed) -> Vec<f32>`: `[3, 7, 21 shares]`, access class x NAT behaviour over 16
  default-shape metros, summing to 1.

## 10. Counterfactuals: a UPnP/PCP client and an IPv6 listener (`cewp-cli nat-cf 1`)

Neither exists in edge at 8e46165 (section 2). Same 256 correlated metros, pairs and seeds as the
section 4 regime table, and the same 256 streets; case (a) reproduces that table exactly.
**Every number in this section is MODEL** (computed from MODEL/FRONTIER inputs). Relay share is
the weighted share of pairs needing a forwarder, mean (se) [p10, p90] across metros; street =
community-pair relay share per street, p10 / p50 / p90; gain = (a) minus the case.

Cases: (a) as shipped; (b-l) `port_mapping_client` = 1, listener only: a home node behind a
router with UPnP/PCP on maps its listener port and is dialled like a public listener; (b) the
client also maps the socket each device punches from, so that socket is endpoint-independent in
mapping and filtering (a phone on the home Wi-Fi gains here, not in (b-l)); (c) `ipv6_listener`
= 1; (d) (b) and (c); (e) what leviculum#101 builds (section 10.6): home nodes map their
direct-link session sockets only, no listener, phones off (`port_mapping_listener` = 0,
`port_mapping_phones` = 0).

**Not regenerated under the per-pairing rates.** The tables of 10.1 to 10.6 are the earlier rule
(single `punch_success_share` 0.90, no port prediction). Re-run 2026-12-08 under leviculum's pair
table (`cewp-cli nat-cf 1`): (a) as shipped 0.293 [0.160, 0.460], street p10 / p50 / p90 0.085 /
0.327 / 0.729; (b-l) gain 0.039; (b) 0.088; (c) 0.001; (d) 0.088; (e) 0.031. The table already
reaches part of what a mapping client would, so the mapping gain shrinks from 0.138 to 0.088 for
(b) and from 0.047 to 0.031 for (e). Direct share, room peers off one LAN, (a): home x home 0.701,
phone x home 0.615, phone x phone 0.552 (before 0.521, 0.371, 0.304). Regenerating the prose is owed
(`FSD/twin/OWED.md`).

### 10.1 Expected regime

| case | relay share | gain | street p10 | p50 | p90 |
|---|---|---|---|---|---|
| (a) as shipped | 0.437 (0.006) [0.309, 0.551] | - | 0.310 | 0.597 | 0.876 |
| (b-l) listener only | 0.373 (0.006) [0.253, 0.489] | 0.064 | 0.247 | 0.495 | 0.766 |
| (b) listener + punch socket | 0.299 (0.006) [0.186, 0.440] | 0.138 | 0.137 | 0.267 | 0.722 |
| (c) IPv6 listener | 0.436 (0.006) [0.306, 0.549] | 0.001 | 0.310 | 0.597 | 0.870 |
| (d) (b) + (c) | 0.299 (0.006) [0.184, 0.439] | 0.138 | 0.137 | 0.267 | 0.722 |
| (e) leviculum#101 as built | 0.390 (0.005) [0.277, 0.504] | 0.047 | 0.274 | 0.517 | 0.775 |

Mechanism mix (weighted pairs; `relay` = no mechanism at all, a punch still fails 10%):

| case | LAN | public listener | port mapped | IPv6 punch | hole punch | peer-reflexive | relay |
|---|---|---|---|---|---|---|---|
| (a) | 0.347 | 0.037 | 0 | 0.121 | 0.033 | 0.044 | 0.417 |
| (b-l) | 0.347 | 0.037 | 0.097 | 0.103 | 0.026 | 0.034 | 0.357 |
| (b) | 0.347 | 0.037 | 0.097 | 0.103 | 0.044 | 0.097 | 0.275 |
| (c) | 0.347 | 0.041 | 0 | 0.118 | 0.033 | 0.044 | 0.417 |
| (d) | 0.347 | 0.041 | 0.095 | 0.102 | 0.044 | 0.097 | 0.275 |
| (e) | 0.347 | 0.037 | 0 | 0.121 | 0.042 | 0.087 | 0.365 |

Direct share, room peers not on one LAN (family and community pairs; home = the household's
fixed endpoint, phone = on Wi-Fi or a carrier):

| case | home x home | phone x home | phone x phone |
|---|---|---|---|
| (a) | 0.521 | 0.371 | 0.304 |
| (b-l) | 0.749 | 0.590 | 0.304 |
| (b) | 0.749 | 0.602 | 0.498 |
| (c) | 0.524 | 0.375 | 0.304 |
| (d) | 0.750 | 0.604 | 0.498 |
| (e) | 0.710 | 0.557 | 0.304 |

### 10.2 `router_upnp_share` sweep (Expected; the calibration does not involve it)

| upnp | homes map-capable | (b-l) relay (gain) | (b) relay (gain) | (b) street p10 / p50 / p90 | (b) direct home x home / phone x home / phone x phone | (d) relay | (e) relay (gain) | (e) street p10 / p50 / p90 | (e) direct home x home / phone x home / phone x phone |
|---|---|---|---|---|---|---|---|---|---|
| 0.2 | 0.125 | 0.416 (0.021) | 0.390 (0.047) | 0.207 / 0.530 / 0.805 | 0.603 / 0.448 / 0.368 | 0.389 | 0.422 (0.016) | 0.289 / 0.575 / 0.834 | 0.590 / 0.432 / 0.304 |
| 0.4 | 0.259 | 0.395 (0.042) | 0.345 (0.092) | 0.169 / 0.401 / 0.756 | 0.681 / 0.524 / 0.431 | 0.345 | 0.406 (0.031) | 0.282 / 0.537 / 0.796 | 0.654 / 0.493 / 0.304 |
| 0.6 | 0.404 | 0.373 (0.064) | 0.299 (0.138) | 0.137 / 0.267 / 0.722 | 0.749 / 0.602 / 0.498 | 0.299 | 0.390 (0.047) | 0.274 / 0.517 / 0.775 | 0.710 / 0.557 / 0.304 |
| 0.8 | 0.538 | 0.351 (0.086) | 0.255 (0.182) | 0.103 / 0.184 / 0.631 | 0.803 / 0.680 / 0.564 | 0.255 | 0.374 (0.063) | 0.259 / 0.476 / 0.724 | 0.755 / 0.623 / 0.304 |

(se of every relay mean 0.006 to 0.007.) The gain is close to linear in the share of homes whose
router would map: 0.34 to 0.38 of relay share per unit of map-capable homes for (b), 0.16 to 0.17 for (b-l).

### 10.3 Other regimes

| regime | (a) | (b) (gain) | (c) (gain) | (d) (gain) | (e) (gain) | street p50 (a) -> (b) / (e) |
|---|---|---|---|---|---|---|
| Optimistic | 0.288 (0.006) [0.169, 0.429] | 0.214 (0.074) | 0.286 (0.002) | 0.213 (0.075) | 0.268 (0.020) | 0.299 -> 0.165 / 0.268 |
| Pessimistic | 0.585 (0.003) [0.519, 0.635] | 0.377 (0.208) | 0.585 (0.000) | 0.377 (0.208) | 0.505 (0.080) | 0.918 -> 0.418 / 0.688 |
| Adversarial | 0.653 (0.001) [0.640, 0.666] | 0.604 (0.049) | 0.653 (0.000) | 0.604 (0.049) | 0.633 (0.020) | 1.000 -> 1.000 / 1.000 |

The regimes move the reachability targets but not `router_upnp_share`, so a mapping client gains
the most where punching is weakest (Pessimistic). In Adversarial the gain is an artefact of that:
the regime assumes no home is reachable, yet 0.6 of routers still map. Read the Adversarial (b)
row as "if routers still map", not as a regime result.

### 10.4 What limits the mapping gain
- **CGN and double NAT.** A mapping on the home router opens a port on the router's WAN address;
  behind a carrier NAT or a second home NAT that address is not public, so the mapping reaches no
  one (`port_map_capable` = public IPv4 WAN and UPnP/PCP on). In these worlds 0.675 of homes have a
  public IPv4 WAN with no second NAT: that is the ceiling at any upnp share. At 0.6, 0.404 of homes
  can map. A PCP client could also ask a PCP-capable CGN (RFC 6887); the model gives CGNs no PCP,
  so that path is outside it. Phones on a carrier gain nothing (no router to ask).
- **Listener versus punch socket.** Of (b)'s 0.138 gain, 0.064 (46%) is the listener becoming
  public (b-l) and 0.074 (54%) the punch socket becoming endpoint-independent. They help different
  pairs: the listener lifts every pair with a home node in it (home x home 0.521 -> 0.749, phone x
  home 0.371 -> 0.590) and does nothing for phone x phone (0.304 both); only the mapped punch socket
  lifts phone x phone (0.304 -> 0.498), via a phone on a mapping-capable home Wi-Fi. A client that
  maps only the listener port leaves half the gain on the table.

### 10.5 Why an IPv6 listener gains almost nothing
- The model gives an IPv6 home an open inbound firewall with `fixed_v6_fw_open` = 0.05, class
  **FRONTIER** (RFC 6092 recommends a stateful default; no measured number). In these worlds 0.422
  of homes have global IPv6 and 0.046 of those have no inbound firewall, about 2% of homes.
- A listener helps only a host that accepts an UNSOLICITED inbound connection. Behind a stateful
  IPv6 firewall the dial is dropped; that home's direct IPv6 path comes only from the simultaneous
  send of the punch, which leviculum already does on the dual-stack session socket (`Ipv6Punch`).
  So a stateful-firewall home gains nothing from a listener that the IPv6 punch does not already
  give. The open-firewall homes already punch over IPv6 with room peers too; the listener adds only
  the 10% of punches that fail and pairs that may not punch (not room peers).
- (c) is therefore a gain of 0.001 (Expected), 0.002 (Optimistic), 0.000 otherwise, inside one se.
  Only if `fixed_v6_fw_open` were far higher than the FRONTIER guess would it matter; B6 / B1 of
  section 5 would measure it.

### 10.6 Case (e): the rule leviculum#101 implements
`levi-portmap` sent the rule its branch implements (leviculum `feat/101-port-mapping`, local, not
pushed; I have not read that code). It said which parts it verified (in code and tested against
loopback fakes) and which it inferred (RFC and router behaviour, not yet seen on a real router).
Case (e) encodes the rule as follows:
- **What gains.** A home node with one NAT and a public WAN, whose router answers PCP, NAT-PMP or
  UPnP-IGD with a bounded lease, maps each direct-link session socket. That covers this model's
  `port_map_capable`: public IPv4 WAN, no CGN, no double NAT, `router_upnp_share`. The mapping is
  endpoint-independent for mapping and for filtering, so the home's socket takes a punch from any
  peer, symmetric or behind a CGN. That is `v4_punch` with the mapped end counted as EIM/EIF. The
  existing peer-reflexive path carries it. The lease and protocol rules are levi's inference from
  RFC 6887 and RFC 6886.
- **Only proposed pairs.** Room peers and call members only (`PairCtx::may_punch`). The punch
  still succeeds at its per-pairing rate (section 2.3).
- **Not live: the TCP listener.** Edge publishes no live IP hint for a home, so (b-l)'s listener
  remains a counterfactual even with that branch (`port_mapping_listener` = 0 in (e)).
- **Phones off.** Platform limits on Android and iOS, and suspended apps stop renewing their
  leases (`port_mapping_phones` = 0).
- **No gain:**
  - CGN, double NAT, a router speaking none of the three, permanent-lease-only UPnP routers
    (refused). These are already outside `port_map_capable`, except permanent-lease UPnP, which
    the model does not separate. Read `router_upnp_share` as "bounded-lease capable".
  - Same-router pairs (LAN or hairpin, unchanged).
  - More than 32 mapped sessions per node: not modelled; no home in these worlds has 32 room
    peers at once.
- **IPv6 listener.** A [::] listener gains a TCP dial only through an open firewall, or a
  pinhole the mapping client requests (PCP MAP over IPv6, IGDv2 AddPinhole). The model has the
  open-firewall part (c). It does NOT model pinholes, which would turn a stateful-firewall home
  into a listener for pairs that are not room peers. For room peers the IPv6 punch already gives
  the path, so the missing gain is bounded by the non-room-peer pairs (5% of the act mix) and by
  the 10% of punches that fail. Session sockets get no pinhole, and direct links over IPv6 are
  not new. Both match the model's `Ipv6Punch`.

Result (Expected): (e) relays 0.390 against 0.437 shipped, a gain of 0.047. That is a third of
(b)'s 0.138 and less than (b-l)'s 0.064:
- Without a listener, a mapped home connects only with room peers, at 90%, where (b-l) connects
  every pair for certain.
- With phones off, phone x phone gains nothing (0.304 in both).
- Most of the gain is in pairs with a home node: home x home 0.521 -> 0.710, phone x home
  0.371 -> 0.557.

Over the upnp sweep (e) gains 0.016 / 0.031 / 0.047 / 0.063. Pessimistic gains 0.080, Optimistic
0.020. Two things would add most beyond (e):
- a phone on the home Wi-Fi mapping its own session socket, up to (b)'s 0.138, against the
  mobile limits levi lists;
- edge advertising a live home address, the (b-l) listener part.
