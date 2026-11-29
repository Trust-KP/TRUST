# When the Dashboard Turns Amber
## How Operational Risk Emerges from Operational State

### Author: Kok Pian Gew, AIA C.Act
### Version: Full paper draft v0.50 (Abstract, Introduction, Parts I–III; handoffs between Parts)
### Year: 2026
### Status: Working draft for the 2026 CAS Risk Call (first full draft due 1 February 2027)

*Working title, taken from the proposal. This paper is written in a personal capacity on the author's own time and equipment, from synthetic data. The views are the author's own.*

**Keywords:** operational risk; operational state; capital modelling; property and casualty insurance; loading; dependence; budget; actual versus expected

---

# Abstract

Insurers budget for the cost of running their operation, yet operational risk is usually measured as a flat charge or a standalone loss distribution that sits beside the risks it affects. Both can give insurers in very different operating conditions the same capital. This paper proposes that no operational loading exists without a named variable in the capital model on which it acts. Operational risk is the deviation of the operational effect on that variable from the amount the budget already carries, and it rises as the operational state of the responsible team deteriorates. States are simulated alongside the underlying risk, inferred from indicators insurers already report, and applied as proportional or additive loadings through the insurer's existing financial projection. The result separates operational from underlying risk, produces dependence from shared states, and reproduces today's frequency-severity capital exactly before any refinement. A synthetic worked example and open-source code are provided.

---

# Executive Summary

*To be drafted last: one to two pages covering the research gap, the research question, the methodology, the results, and their relevance and the way forward (call requirement).*

---

## Table of Contents

*To be generated once Parts I to V are drafted.*

---

# INTRODUCTION

## Purpose

Before a catastrophe, the reinsurance team's dashboard is amber because experienced staff have left. After the catastrophe event, claims, reinsurance and finance teams turn red together. Recoveries are collected in full, but only after disputes with the reinsurance panel that raise legal costs, slow subrogation and strain a broker relationship. None of this is booked as an operational loss; it is absorbed in the income statement within claims, recoveries and expenses. The excess over budget is treated as business-as-usual noise, although it changed the result in the year it mattered most.

Insurers already budget for the cost of running their operation, within operating expense and within their claims and recovery assumptions, often with a margin, much as an IFRS 17 risk adjustment sits above best estimate. Operational risk, as this paper uses the term, is how far the actual income statement may depart from that budget, beyond changes in volume.

Capital for that risk should meet three tests. It should be sufficient, free of double counting, and testable against experience. Sufficient means that it covers adverse deviation of the operational effect on the insurer's chosen capital basis; this paper uses a one-year 1-in-200 adverse deviation of the reported result, read alongside the ultimate view. 

Current methods meet these tests only in part. A flat charge, such as the NAIC's 3% risk-based capital add-on, can give insurers with materially different operating conditions the same charge. A standalone loss distribution joined to other risks by a copula sits beside the risks it affects, and the effect may then be hidden in a wider coefficient of variation or in a stated model limitation.

The operational risk framework discussed by Brehm et al. (2007) treats operational risk as a separate component of economic capital, and calls the setting of the plan loss ratio, the prior expected loss ratio that reserving takes from the plan, the fulcrum of that risk. This paper places the fulcrum of operational risk at the budget: the budget, adjusted to the opening state, is the mean, and operational risk is the deviation from it.

Every risk enters through the operation of the insurer, but not every risk the insurer faces is operational. A loss begins at its source, such as a storm, a court or a market, and passes from ground-up loss to insured loss to the insurer's share; that uncertainty is underlying risk. The operation's own part is the state in which the insurer chooses the exposure, holds it and delivers on it.

## The principle

The framework rests on one principle: **no operational loading exists without a named variable in the capital model on which it acts**.

As in a catastrophe model, an operational effect arises where an exposure meets a condition. The exposure is the set of variables the capital model already simulates. The condition is one dimension of the operational state of the team that produces or handles them. The team is the unit that holds a state. The systems and third-party providers it relies on hold states of their own in its environment, so every team that relies on the same system or provider shares part of that state. Operational risk rises as a team's state deteriorates and falls as it improves. Because every number on the financial statement comes from an operation, the state acts as a layer of secondary uncertainty on each item the operation can move, driven by the shared state as a common shock. In principle, this is no different from applying claims inflation on a class of business.

For any variable *X*:

$$\tilde{X} = X \prod_i (1+k_i) + \sum_i K_i, \qquad O = \tilde{X} - X$$

Each *k*<sub>*i*</sub> is a proportional loading from register entry *i*, whose size depends on the state of the condition it draws on, and each *K*<sub>*i*</sub> an additive cost from an entry, such as a dispute or a fine. *O* is the **operational effect** on *X*, whose expected value the budget already carries. Operational risk is the deviation of *O* from that expected value: a state-dependent effect on variables already in the capital model, not a separate loss distribution.

When a dashboard turns amber, the model can then show how unusual that state is and which variables it will reach, before any loss appears, so that finance, treasury and claims can prepare, and report, in advance.

## What the framework delivers

Five results follow from the principle, and together they answer the three tests.

1. **Separation.** Underlying risk, operational risk and parameter uncertainty become separate, and operational effects now implicit in insurance risk parameters become explicit, so nothing is counted twice.

2. **Dependence from structure.** Shared states produce the dependence, so correlation is an output to test, not an input to assume.

3. **Compounding.** Weakness in one condition amplifies another, so the tail reflects how conditions combine.

4. **Mean and tail.** The budget, adjusted to the opening state, carries the mean, and capital covers adverse deviation. On a regulatory basis favourable operational deviation is floored at zero in every simulation, so a good state never reduces capital; an economic basis keeps it where it is evidenced and challenged.

5. **Nesting.** The flat charge is a single constant loading, and frequency-severity is the additive case. Today's loss distribution, and its capital under the existing aggregation, is therefore reproduced exactly before any refinement, and every later change can be tested against it.

## Scope

This paper describes a modelling framework for operational risk in an insurer's capital model, and develops it for a property and casualty insurer or reinsurer. The model follows the insurer's operating model as it is recorded, at the granularity the insurer already keeps, and never requires the operation to change to fit the model.

It covers:

- the **operational effect**, the movement in any variable of the income statement, balance sheet or chosen capital basis that arises from the operational state;

- the **operational state** of each team, with the systems and third-party providers it relies on holding shared states in its environment, simulated alongside the underlying risk and inferred from the key risk indicators, performance measures and traffic-light ratings the insurer already reports;

- the **loading** that turns a state acting on an exposure into an effect on a named variable;

- the **financial result**, run through the insurer's existing projection with and without the loading, so that the difference is the operational effect;

- the **use of the model** across the risk control cycle, and a **worked example** on a synthetic insurer with open-source code.

The framework is proportional. Most insurers need only firm-level states on a few material variables, and detail is added only where review shows it changes the answer. The structural results hold at every level of detail.

## Non-Scope

This paper does not propose a replacement for regulatory capital formulas or reporting standards. It improves the operational input to a capital model and leaves the regime's architecture unchanged.

It does not measure underwriting, reserving, market or credit risk. It measures how operational conditions move the variables those risks produce. 

It does not treat changes in volume or strategic decisions as operational (Part I). Loadings act on variables before tax. Any tax effect on capital, such as the loss-absorbing capacity of deferred taxes, is applied after the simulation as the chosen capital basis requires, and is not discussed further.

In an internal or economic capital model, some management actions taken in response to simulated outcomes may be allowed; this paper does not discuss them.

It does not prescribe how an insurer should organise or govern its operation. It sets out the roles the method itself needs, such as who proposes a judgment and who challenges it independently (Part I; Appendix C), but not the organisation that fills them. Where this paper refers to indicators, dashboards and controls, it does so as evidence of state and as a means of putting a capital value on a control.

It is a methodology, so it does not parameterise. It fixes the structure: what a state acts on, how an effect enters, and what counts as expected and as deviation. How an operation changes a loss is for the user to interpret and decide, including the effect of a new tool such as the use of AI, which variables it reaches, and by how much. The framework prescribes neither the drivers nor the loadings.

It is not a calibrated model. The worked example uses synthetic data, and its parameters are illustrative.

It is not a validation guide, although it builds in the matters that validators of operational risk models must otherwise address by judgment, such as boundary losses and business-as-usual costs (Kelliher et al. 2024).

## Structure of the paper

Terms are defined where first used and collected under Terms and notation at the end of the paper. The framework adds one field to the risk register and uses data insurers already collect. Parts I to III build and quantify the model, with an annual review against experience. Part IV summarises its uses. Part V works an example and tests the method on synthetic data where the truth is known. Appendices set out the assumptions and calibration, the implementation and transition, the governance and validation, and the operation of the model, and summarise its rules. The appendices and the open-source code are written so that an insurer can implement the method from them.

**Part I: Identify and parameterise.** The owner of each register entry connects it to the variables in the capital model that it affects, and names the indicators that read the state it draws on.

**Part II: Quantify, exposure and state.** The capital model's simulated variables are the exposure module. The operational state is the hazard module, a dynamic Bayesian network of states, moving by Markov transitions with hierarchical drivers and read through indicators, so dependence comes from shared states rather than from a copula set as an input between loss distributions.

**Part III: Quantify, loading and financial result.** The loading is the vulnerability module. The financial module runs the existing projection with and without it, and the five results above follow.

**Part IV: Model use.** The model puts a capital value on each control, supports scenarios and risk appetite set on operational states, and splits each year's departure from budget into volume, state and efficiency, of which only state and efficiency are operational.

**Part V: Survey and worked example.** A short survey places current methods within the framework. The example re-expresses a synthetic multi-line insurer's existing frequency-severity model exactly, then adapts it step by step.

---

# PART I: IDENTIFY AND PARAMETERISE

The Introduction set out a principle, not yet what it applies to. Part I establishes the context and identifies the risks: why operational risk exists, where its boundary lies, and how each risk the insurer records is connected to the variables it moves.

## I.1 Why operational risk exists

An entity with no obligations bears no operational cost. Once it takes on its first obligation, it must run an operation to meet it, and that operation has a cost structure from the first activity: fixed costs, such as systems and premises; semi-fixed costs, which step with headcount or contracts; and variable costs, which scale with volume.

The business plan holds the expected value of these costs, and because variable costs move with volume, a change in volume is not operational risk. Some lines are natural hedges: bonus accruals fall with profit, and cash-settled share awards and their social charges move with the share price. Operational risk is the deviation from the mean the plan carries at the opening state. Some of it arrives as event-driven additive costs, for example recruitment and temporary staff after turnover, remediation and consulting after a control failure, fines and redress, the impairment of capitalised software after a failed project, or the cost of a stressed exit from a provider. The rest arrives through the variables that the operation produces, such as claims, recoveries and reserves.

A new line of business shows the split between the two. Before launch, the line exists only as an operation: a team, a system and a project budget. Once business is written, the uncertainty of the exposure is underlying risk, and the operation remains as the state in which that exposure is chosen, held and delivered.

## I.2 The boundary with other risks

The boundary is drawn by asking what failed. Five cases cover most of the ground.

**Process.** If an exposure was chosen within appetite, the process was followed and the outcome was still bad, that is underlying risk. If the process failed, or a decision was taken on information the insurer should have had, it is an operational effect.

**Wording.** Coverage that was intended and priced is underwriting risk. Coverage paid because the wording was weaker than intended is an operational effect on the claims variable. Where a court reinterprets a wording the whole market used, the shock belongs to the external legal environment, and it is operational only to the extent that the insurer's wording was worse than its peers'. A wording gap is a common shock: it reaches every policy that shares the wording at once, across accident years and possibly lines, and does not diversify with volume.

**Parameters.** Parameter risk and operational risk divide at a credibility threshold. Before the evidence is credible, a wrong assumption is parameter risk. Once a test of actual against expected would have flagged the gap, continuing to hold the assumption is a failure of the process that sets assumptions, and the deviation from that date is operational. The test and its threshold are set in advance, as part of the assumption-setting process, so the line cannot be drawn after the event to suit the result. It is the same line accounting draws between a change in estimate and an error: whether the information was available and reliable.

**Reinsurance.** Classification follows the balance sheet. A cedant's operational failure, such as a claims-handling error that inflates ceded losses, is insurance risk for the reinsurer: the reinsurer does not run that operation, and it prices and reserves the business as risk assumed. The reinsurer's own operational risk lies in how it assesses and monitors the cedant, for example a claims audit that was due before renewal and not carried out.

**Strategy and reputation.** Strategic decisions, such as the price paid for an acquisition, change the structure of the capital model, meaning which variables exist and how they depend on each other, rather than a variable within it. They go to stress testing. The execution of an acquisition is different: advisers' fees, integration cost and a weakened opening state for the combined teams all act on named variables and stay in scope. Reputation stays in scope for the same reason. It reaches the capital model through named variables, such as lapses, new business, the price of reinsurance and collateral. Where a regulatory basis excludes it, the capital basis removes it, as it floors favourable deviation (Part III).

## I.3 The one added field

Every entry in the risk register already has an owner: a department, function or committee, which identifies the team or teams whose state the entry draws on. The framework adds one requirement. The owner connects each entry to the named variables in the capital model that it affects, and states how the effect enters: proportionally (*k*), where the effect scales with the variable, such as leakage on claims, or additively (*K*), as a cost that does not scale with it, such as a dispute or a fine.

A change in how a variable is produced enters the same way, as loadings on the variable in the periods it moves. Changes beyond that, to the model's parameters or structure, such as a different settlement pattern or a regulator-imposed remediation programme, are not simulated on every parameter. In proportion to their materiality, they are run as stress tests with alternative parameters (Part IV).

The connection is many to many. One entry can reach several variables: the reinsurance team's dispute entry reaches recoveries, legal expense and claims. One variable can be reached by several entries. A wording entry connects to every line that uses the same template, which can show where assumed diversification between those lines is overstated.

Each connection is a judgment, as scenario parameters are today. The framework does not remove that judgment. It makes the judgment explicit, attaches it to a variable that can be observed, and tests it each year against experience (Part II).

Each judgment needs four roles: the owner proposes it, actuarial translates it to base variables and to *k* or *K*, a committee approves it, and an independent challenger reviews it with at least one reading from outside the team (Appendix C). The added field is a small set of attributes per entry, chiefly the teams and conditions it draws on, the variables it reaches, the loading type and the indicators that read it (Appendix D).

## I.4 From proxy to state

The operational state is the risk factor in this framework: the true state of a team. It is not observed directly, and no single measure of it is complete or objective, for three reasons. It is a quality, not a quantity: parts of it can be counted, such as staff numbers or system availability, but these are inputs to the state, not the state itself. Its readings are produced by the operation being read, through self-assessment and the choices made in reporting. Its effects appear only after a lag, often when an error is detected downstream.

Pricing faces the same problem. Driving behaviour is the risk factor in motor insurance, and the insurer rates instead on age, vehicle and territory, the observable rating factors that predict the losses it causes. Each rating factor is admitted because it predicts, and it is tested against experience.

The framework applies the same discipline. The state is read through observable proxies: the key risk indicators, performance measures and traffic-light ratings the insurer already reports. A proxy is admitted only if it predicts operational effects. Proxies from one source count as one signal, and each is cross-checked against an independent one, because a team that reports its own indicators can move them without changing its state. So at the identify step, each owner names, alongside the variables an entry reaches, the indicators that read the state it draws on. The state is then estimated, not observed directly. Part II sets out how the estimate is made, and the annual review tests each proxy as a pricing actuary tests a rating factor. Existing scenario assessments, loss-event records and control self-assessments are kept as inputs (Appendix B).

## I.5 What is recorded

An operational effect that is not recorded stays hidden. It is absorbed in claims, recoveries and expenses as business-as-usual noise, which is the case this paper opens with. The framework therefore keeps one record for each effect it identifies, with its origin, its dates of occurrence and detection, its status and its amounts, built from the logs the insurer already keeps; where a field is not held, it is estimated or left open (Appendix D). Corrections are booked to the period of origin, and the gross error and its correction are shown separately, so that a correction does not hide the error it reverses.

Recording does two different things. Classifying a record to a register entry is what makes it count as an operational effect: the rule, not the event, decides. Recording a loss that happened anyway reports it. The first is judged by whether the classification rules work, the second by whether the record is complete. Records that fit no entry go to a gap register, which the annual review uses to test whether the register is complete.

## I.6 The starting point and past effects

Today's frequency-severity model enters unchanged as a single entity-level additive term, with its existing aggregation with other risks. The opening operational risk figure is therefore identical to today's; only structure and documentation change. An insurer that keeps no indicator history stays at this starting point. From there the model is refined step by step as evidence allows (Part V; Appendix B). Each register entry sits in one place only, either in the frequency-severity block or as a loading, never both.

Past operational effects already sit in the data used to parameterise other risks. Leakage from a weak claims team raises mean severity in the history and widens its dispersion, so insurance-risk capital stays inflated after the weakness has been fixed. Each loaded variable is therefore declared as calibrated at a stated level, the base level or the historical state, and is loaded relative to that level, so that no effect already in its parameters is loaded again. Such effects can be relocated to operational risk, much as a reserving actuary isolates a calendar-year effect or adjusts a triangle for a change in case reserve adequacy (Berquist and Sherman 1977). Relocation is not exclusion: the expected loss is conserved at the historical state and only its attribution moves. Capital can still change, because the relocated effect now depends on the operational state and its dependence with other risks changes with it; that change is shown as a separate step. Relocation runs in both directions: where the history ran in a better state than today's, it raises the operational loading. Its procedure is in Appendix B.

Part I leaves each risk named, connected and recorded, but not yet measured. Part II measures what each can act on, and the state that drives it.

---

# PART II: QUANTIFY, EXPOSURE AND STATE

Part I named what an effect can act on and what reads the state; Part II measures both. Quantification follows the structure of a catastrophe model. The exposure module holds what can be hit, the hazard module holds the condition that hits it, and the vulnerability module (Part III) turns the two into an effect. This Part sets out the first two, and the mean against which the effect is measured.

## II.1 The exposure module

The exposure is the set of named variables the capital model already simulates or projects, from premium, commission and claims by class and underwriting year, with their payment patterns, to recoveries, expenses by category, investment income, provisions and own funds. Each connected operational effect resolves explicitly to the variables it moves. Loadings act on gross variables, and reinsurance terms are then applied in the existing projection, so the ceded share of an operational effect, and its leverage on an excess layer, appear explicitly. An entry error that lifts a gross claim above a retention, and the recovery later clawed back, is operational throughout. The exposure is the output side of the model; the indicators that read the state are the input side (II.4). A measure's role is set by how it is used, not by what it measures: the same quantity can be a named variable, a driver of the state or a reading of it, and the rules in II.3 and II.4 keep these roles apart.

Variables are of two kinds. Base variables are premium, claims, expense, recoveries and investment return. Derived variables, such as the loss ratio, the combined ratio, reserves and capital, are computed from the base variables through their identities. A register entry may be anchored to either. An owner may say that a weak underwriting team raises the loss ratio, while another says that a backlog raises claims. Every loading is therefore resolved to the base variables it moves, and the derived variables are then recomputed.

Two consequences follow. First, loadings anchored to different variables that share a base variable are connected through the identities, without any dependence being specified. Second, the double-counting check becomes mechanical: no base variable may be moved twice by loadings that describe the same effect.

Variables are held by period and by stage. The stages are those the insurer's own accounts and process already distinguish. The income statement already runs in this order, from premium written, acquisition and reinsurance, through premium earned and expected losses, to claims reported, reserved and paid, recoveries, and the cash and investment that follow. An insurer whose claims process has five steps can hold five stages; one stage is the simplest proxy. The two sides of the model meet through the stages each team handles: in a given month, a team's state loads the variables passing through its stages, such as case reserves and payments for the claims team. Where the capital model simulates a variable annually, it is split into monthly flows with the existing patterns, each month is loaded at that month's state, and the months are summed. Holding variables by period is what lets a timing effect enter as a loading. A delayed recovery is a negative loading on the recovery in one period and a positive loading in a later one. A delay that crosses the period end reaches the balance sheet, asset values and provisions without changing the ultimate; one that reverses within the year leaves only lost investment income and a temporary strain on liquidity, which belongs to liquidity management rather than to the one-year capital measure. A dispute settled by compromise or commutation, because the insurer's own failure weakened its position, is an additive cost that does change the ultimate; a dispute over genuine coverage stays insurance risk. Because operational states change how fast information and cash move between stages, they are expected to move the one-year result more than the ultimate, which the worked example tests (Part V).

## II.2 The budget as the mean

The business plan is the operational equivalent of the unexpired premium reserve: the expected cost and effect of operating for the unexpired period, held before any event occurs. Three adjustments turn the plan into the mean.

It earns: fixed costs with time, and activity costs such as claims handling as the claims they serve move through the stages. Deviation is measured against the earned plan.

It is restated to actual volume at unchanged unit costs; that restatement is volume, not operational risk.

Its margin is identified. A plan often holds prudence, such as contingency or headroom, much as a risk adjustment sits above best estimate. The margin is not part of the mean. Where unspent margin is used for discretionary spending, that spending is recorded as a management choice, not as an operational effect; otherwise the history shows plan-level cost and overstates the mean. On a best-estimate basis the margin is a resource that absorbs the first part of an adverse deviation; where reserves are booked with prudence, whether it counts is a choice of the regime. Using it to meet claims is the use of a resource already held, not a management action.

The plan carries each variable at the level of operation it assumes, usually the reference average (II.3), and states that level. The mean of the operational effect is taken from the state at the start of the period, *S*<sub>0</sub>, including the drift expected from there during the year. Because *S*<sub>0</sub> is estimated (II.4), it enters as a distribution over levels: the mean uses that distribution, each simulation draws *S*<sub>0</sub> from it, and the uncertainty this adds is also reported separately as parameter uncertainty. The mean therefore equals the plan only when the opening state is the level the plan assumes; otherwise it is the plan plus an opening-state adjustment. The plan is itself an assumption: an optimistic plan understates the mean, so the plan used is named and its accuracy tested against actual results (Appendix A). For an operational effect *O* on a variable at actual volume *V*:

$$\mu = E[\,O \mid S_0, V\,], \qquad D = O - \mu$$

Operational risk is the distribution of *D*. It has two sources: the state moving away from *S*<sub>0</sub> during the period, and the effect varying within a given state. Where the opening state is weaker than the level the plan assumes, the expected cost exceeds the plan before any loss appears. The shortfall is recognised for the unexpired period in the capital model and in management reporting, the operational analogue of a premium deficiency test. It is booked in the accounts only where an existing test, such as the onerous-contract or premium-deficiency test, already captures the directly attributable part. This is the dashboard turning amber in accounting form. A team that opens at its best has the reverse: a low mean, but deviation that is mostly adverse, since there is little room to improve.

## II.3 The hazard module: the operational state

The team, meaning the insurer's own organisational unit as its records and dashboards already show it, is the unit that holds a state, and the state is team by condition, moving monthly; lifecycle stages sit on the exposure side (II.1). How a team is followed through a reorganisation, and how a new team starts, is set out in Appendix B. Each team's state has four conditions: relationship; process and data; governance and control; and capacity. The state is the set of the four condition levels, with no single team level in the model: a team may stand at 5 on relationship, 3 on process and data, 4 on governance and control and 2 on capacity. Each register entry draws on one or more of those conditions, and its loading responds to them (Part III). A single team value, where one is reported, is a summary for reporting only. A system or third-party provider that several teams rely on holds a state of its own in their environment. Each team inherits part of it (below), and a critical outage can also act directly through its own register entry, reaching the variables of all those teams at once. A provider used by several insurers holds one state, which each of them inherits in part; a reinsurer exposed to those insurers sees it as a common shock across its cedants.

Each condition sits on a bounded seven-level scale, from 1 (worst) to 7 (best). The scale is in standard units of a latent state, measured across a reference population of teams. Level 4 is the average, and the levels are bands rather than equal steps, with levels 2 and 6 centred near one-in-twenty (Appendix A). The anchors fix what a level means; how a team moves between levels is estimated from its own history. For one insurer, the reference is its own teams pooled over time, which compares teams but cannot show that all of them are weak; a reference across insurers needs an external body (Part V). The limit is not new, since a frequency-severity assessment scored by the same owners can understate a weak operation in the same way, but the framework makes it visible (Appendix C). Level 4 is typical practice, not the ideal, which is a target state set as appetite (Part IV).

Level 4 is also the base level. Its expected loading is zero, as a base level in a rating model has a relativity of one, and the expected amount sits in the plan. Every other level has its own loading, estimated level by level, so the distance between levels needs no numerical meaning for the loading. Normal friction at level 4 still produces deviation around zero, which is the within-state source of operational risk.

Each condition moves monthly by its own transition matrix, with a heavy diagonal, since conditions persist; longer horizons follow as in credit rating migration. A bounded scale pulls towards the middle, so the calibrated matrix gives a steady state and the expected time to return from amber or red. The pull is estimated from observed history, which already contains past interventions; any further intervention is a choice of capital basis (Appendix C). Capital read at the opening state and at the steady state shows what today's condition costs or saves (Part IV).

States nest: from the external environment, such as the underwriting cycle or labour-market tightness, through the insurer and its departments to each team. The parent's state selects the child's transition matrix. In the simplest form there is a base matrix and one or more stressed matrices, chosen each month by the state of the level above, as credit migration uses matrices by economic cycle. A continuous refinement tilts the base matrix by a shared latent driver, the same one-factor structure that underlies the Basel capital formula for loans. For a latent driver *Z* at level *ℓ* with inherited weight *w*:

$$Z_\ell = \sqrt{w}\,Z_{\text{parent}} + \sqrt{1-w}\,\varepsilon_\ell$$

The weight is estimated from the data (Appendix A). Either way this is a factor structure on states; how it differs from a copula set as an input is set out in Part III. The environment's direct effect on an underlying variable, such as inflation on claim severity, stays in that variable. Only its effect on the operation is operational.

Transitions can depend on drivers of two kinds: external quantities, such as labour-market tightness and vacancies, and quantities the capital model simulates, such as open claims per handler. The second kind makes capacity strain arrive with a claims surge within the same simulation. Each measure is given one role, as a driver of the state or as a reading of it (II.4), never both, since a measure that both causes and reads the state would be counted twice. Drivers enter with a one-month lag, so a state depends on the drivers of the month before and the order of calculation does not matter. Shared states, not an assumed correlation, are the source of dependence (Part III).

## II.4 Reading the state

The state plays the part of the intensity measure in a catastrophe model, such as wind speed at a site; indicators are the readings from which it is estimated, as station records are for a windfield. Indicators, such as error rates, turnaround times and the time to first contact, become proxies once shown to predict (Part I), and a traffic-light rating summarises one or more of them, by the worst, a weighted score or judgment (Terms and notation). The links are many to many: one rating combines several indicators, one indicator can read more than one condition, and each condition is read by several indicators.

Each reading is treated as an emission of the state, and the state is estimated from the reading history by hidden-Markov filtering, the simplest form of dynamic Bayesian network. The link is probabilistic, not a fixed cut. Normal operation involves friction, so the state the plan assumes comes with mostly green readings and some amber locally. A single amber moves the estimate little; amber that persists, or spreads across indicators, moves it more. Thresholds are set to draw attention, so amber is meant to fire often. Readings that stay green for a long time point either to a strong team or to green reported over a weak measure, and the income-statement test tells the two apart. The probability of each reading in each state is estimated from the history, not prescribed. Where an insurer keeps no indicators, there is no state to estimate, and the method stays at today's frequency-severity figure (I.6).

Three rules apply. Indicators are weighted by tested reliability rather than equally. Where the history of the underlying indicators exists, it is used in preference to the composite rating, which discards information; the proportionate starting point is one indicator or rating per condition per team, read one to one. An indicator that is also a named variable, such as claims-handling expense, is not used in the same period as evidence for a state that then loads that variable, since the model would otherwise infer the state from the outcome it loads; it can be used with a lag, or for other variables.

The insurer's existing indicators can be supplemented by behavioural proxies for drivers that cannot be seen directly, such as the share of errors a team finds itself rather than having them found downstream (Appendix A).

An indicator's meaning is set by convention and can drift while the number looks the same. The framework does not claim immunity from gaming; it makes gaming detectable, through the controls in Appendix C.

## II.5 The annual review

Each year the review asks whether amber and red ratings foreshadowed operational effects, and recalibrates loadings, transitions, proxies and shared states as a pricing or reserving review would. One case needs care: a misread state and a mis-sized loading can look alike, and are told apart by other proxies and by the timing of effects.

The update follows Bayesian credibility. The owner's judgment is the prior, the state and outcome history is the evidence, and the weight on evidence grows with it:

$$\hat{k}_{\text{new}} = Z\,\hat{k}_{\text{experience}} + (1-Z)\,k_{\text{prior}}$$

Where histories are short, the prior carries more weight and weak data shows as parameter uncertainty (Appendix A). Three rules keep the update honest. Data enter once. The prior, the test of actual against expected and its threshold are fixed in advance. Revisions run only through the previous posterior, so absorbed data are never used to re-tune the prior. The same rules give parameter uncertainty a form that decays as data accrue, and make the credibility threshold of Part I a computed value.

The review is annual, but the state is renewed between reviews: a reading that crosses a threshold set in advance triggers an out-of-cycle review, and a state whose readings have stopped has its uncertainty widened rather than its last level carried forward (Appendices A and D). Outcomes that no register entry anticipated go to the gap register; the register is extended openly, never redrawn in silence.

Part II leaves the exposure and the state measured, but apart. Part III joins them.

---

# PART III: QUANTIFY, LOADING AND FINANCIAL RESULT

The vulnerability module turns a state acting on an exposure into an effect on a named variable, and the financial module runs the insurer's existing projection with and without it; the sequence of a run is set out in Appendix D. This Part follows an effect from where it begins to what holds over time.

## III.1 Where an effect begins

A state and an exposure exist apart (Part II). A team can be weak while the variables it handles are quiet, and a variable can move while the team is sound; neither is an operational effect. An effect begins only where a state meets an exposure, as damage in a catastrophe model begins only where a hazard meets a building. At the base level nothing is loaded in expectation: the plan already holds the cost of operating there (II.2), and what friction produces at that level is variation around zero.

What makes an effect operational is its source, not its form. An economic scenario's inflation path loads claim severity, and a rating transition moves a counterparty's default probability. The operational state is one more driver of the same kind, and an effect whose source is the operation is operational, wherever it lands.

## III.2 How a state produces an effect

Each register entry carries, for each condition it draws on, a relativity at each level of that condition, with level 4 at one: a weaker level raises the variable the entry reaches, a stronger level lowers it, and where an entry draws on several conditions their relativities combine.

Effects arise where work passes from one step of the operation to the next. Each handover is a gate. A gate in a weak state lets more errors through and catches them later, so its state drives both the size of an effect and how long it stays hidden. A gate's strength is evidenced by what it catches against what escapes it downstream, not by self-assessment alone.

Each effect has a reach, the share of the variable it touches. A systemic error in a shared process, or a fault in a new process, reaches everything that passes through it while the fault lasts; a new starter's errors reach the share of the work that person handles; a keying error reaches a single claim. Narrow effects diversify across the book and wide ones do not. Even narrow effects move together, though, because the state that raises their probability is shared by everything the team handles that month. And the state persists from month to month, so a run of weak months, not a single one, produces the tail.

Two kinds of line are treated differently. A line that is operational in full, such as most general expenses, or claims-handling expense once it has been moved out of insurance risk, has the plan amount as its base, and its whole deviation from plan is operational. A line that is loaded, such as claims or recoveries, keeps its underlying risk, and only the state-driven increment is operational. Natural hedges, such as bonus accruals that fall with profit, sit on their own variables and net within the simulation.

## III.3 How effects are represented and combined

**The loading.** The level-by-level table of relativities is the reference form. A user may instead use steps over ranges of the latent state, a smooth function of it, or a distribution of sizes. Where an entry draws on several conditions, its relativities multiply, as rating factors do in a log-link model (Appendix A). For entry *i* drawing on conditions *c* at levels *S*<sub>*c*</sub>:

$$1 + k_i(S) = \prod_{c} r_{i,c}(S_c)$$

**The effect model and its expected value.** The loading is applied month by month on the simulated path of states, through an effect model the user chooses. The method fixes where an effect acts and what counts as its mean and its deviation, not how the effect is generated, just as a loss may be modelled by frequency and severity, by model points, through a loss ratio, top down or bottom up. One effect may be certain at a given level. Another may occur only with a probability, as a Bernoulli trigger. Another may step up through thresholds: no loading below a first threshold, a loading *A*<sub>1</sub> between the first and the second, and a larger *A*<sub>2</sub> above. Another may draw its size from a distribution. Writing *L*<sub>*s*</sub>(*X*<sub>*t*</sub>) for the effect at level *s* on variable *X*<sub>*t*</sub> in month *t*:

$$E[O] = \sum_t \sum_s P(S_t = s)\, E\big[L_s(X_t)\big]$$

For a trigger with probability *p*<sub>*s*</sub> and a proportional size *l*<sub>*s*</sub> or an additive size *K*<sub>*s*</sub>, the inner term is *p*<sub>*s*</sub> *l*<sub>*s*</sub> E[*X*<sub>*t*</sub>] + E[*K*<sub>*s*</sub>]. There is no single model of the whole operational risk distribution: each register entry carries its own effect model, and the distribution of the total is read from the run.

**Compounding.** It comes from the product form. Two weak conditions acting on the same variable multiply their relativities, and two entries acting on the same variable multiply their loadings, so the tail reflects how conditions combine rather than adding them.

**Dependence.** It comes from shared states. Every variable a team's state reaches moves with that state, across every line the team handles. Teams that rely on the same system, provider or parent inherit part of the same state, and the parent's state selects their transition matrices (II.3). Correlation between variables, and between operational and other risks, is therefore an output of the run.

**The implied dependence structure.** Every joint distribution has a copula, so this structure has one too, and it can be read from the run. The difference is where it comes from. In current practice a copula is an input: a correlation matrix set between marginal loss distributions. Here it is an output of shared states and drivers, and it differs from the input kind in four ways. It acts on states, which persist, so dependence has memory: a weak month raises the chance of the next. It is estimated from how indicators and outcomes move together, not set as a matrix between totals. It reaches each variable through that variable's own loading, so dependence differs by variable and is strongest in the tail, where weak states coincide. And a change in one team's state changes the joint result locally, without re-estimating a matrix for the whole model. Mixing calm and stressed states produces skewness and heavy tails even where each state on its own is light-tailed, so capital is read from the simulated quantile, not from a moment approximation. Where an existing aggregation engine needs a copula as an input, the one implied by the run can be passed to it.

## III.4 What the method admits

The method admits an effect only under rules fixed before the run, of three kinds.

**Loading.**

- The loading acts on the estimated state, not on the reading, so the amber that normal friction produces is not loaded again.
- Whatever form an effect model takes, its expected loading at level 4 is zero.
- Interactions beyond the multiplicative are included only where the challenger model finds them, and are then added as named terms (Appendix A).

**Financial recognition.**

- Each effect acts on gross variables and passes through the insurer's existing reinsurance.
- Risk transferred by contract is recognised only where it is effectively transferred, subject to the counterparty's credit and to availability, which is weakest in the tail, when every insurer draws on the same adjusters at once. Actions decided only after the event carry their cost but not their benefit on a regulatory basis.

**Capital.**

- Separation adds no capital. Capital is the movement of the balance sheet over the year; each risk module measures deviation from its own mean, and expected profit is counted once, at consolidation. Moving an expected cost from insurance risk to operational risk therefore changes no module's capital through the mean; only the volatility that moves with it changes capital. What separation removes is the double count of a stand-alone operational distribution whose mean is still inside insurance parameters.
- On a regulatory basis, favourable operational deviation is floored at zero in every simulated year, applied to the total operational deviation of that year, so a good state never reduces capital. On an economic basis it is kept where it is evidenced and challenged (Appendix C).
- Dependence is admitted because it is tested. The correlations it implies between risk modules are reported against those the current input copula assumes; its tail dependence is compared with stress scenarios; the inherited weight is estimated from outcomes where they allow; and capital is shown over a range of that weight (Appendix C).

## III.5 The financial result

### III.5.1 The paired projection

The financial module is the insurer's whole existing projection: income statement, balance sheet and chosen capital basis, with reinsurance as one part of it. It is run with and without the loading on the same random numbers, with the states drawn on a stream of their own, so the difference is the operational effect and not simulation noise. This is how a catastrophe model shows what secondary uncertainty adds: the same events are run with and without the variability of damage around its mean, and the difference in the loss curve is attributed to it. Here the operational state is that layer of secondary uncertainty, on every variable the operation can move (Introduction). The projection is run on both outcomes rather than on the increment, because financial terms are not linear: retentions, limits, reinstatements and aggregates applied to the increment alone give the wrong answer, as a catastrophe model computes insured loss on the total.

### III.5.2 Timing, correction and ultimate

The result separates timing from ultimate. A delay changes the pattern of payments or recoveries and not their ultimate; where it crosses the period end, its cost lands on asset values, liquidity and provisions. An error changes the ultimate: a claim admitted that was not covered, and whose recovery is then refused, or a dispute settled by compromise because the insurer's own failure weakened its position.

An error that is later corrected is one effect with a life, not two: it occurs, is detected, and is corrected, partly corrected or found irrecoverable, and it is attributed to the stage and period where it arose (I.5). A fully corrected error nets to about zero at ultimate but not on the way: results were misstated at reporting dates inside the window, decisions were taken on wrong numbers, cash moved late, and the correction itself cost effort. The one-year view carries these; the ultimate view mostly does not. Some errors cannot be corrected if they are caught late, such as a recovery lost to late notice. The gross error and its correction are shown separately, with a line in the analysis of change for prior-period effects corrected, so that a weak control does not look costless.

### III.5.3 Undetected effects and risk transfer

Effects that have occurred but are not yet detected are the operational counterpart of incurred but not reported claims. They are estimated from detection hazards that depend on the state of the gates, and they develop like claims: occurred and undetected, detected and estimated, corrected, closed. An operational event triangle by period of occurrence follows, with a roll-forward from opening estimate to closing.

Some operational risk is already transferred by contract. Cover for extra-contractual obligations and losses in excess of policy limits, crime, professional indemnity and cyber insurance, and pre-arranged contingent capacity such as standby adjusters or overflow processing, act in the projection as recoveries on *K* or *k*. Classification follows the balance sheet: the cedant's operational effect recovered under such cover is a claim for the reinsurer.

### III.5.4 Mean, margin and capital

The operational effect has one distribution in three layers. The mean is the plan, adjusted to the opening state (II.2). The margin, where the plan holds one, absorbs the first part of an adverse deviation on a best-estimate basis. Capital covers the deviation beyond, measured on the chosen basis; this paper uses a one-year 1-in-200 adverse deviation of the reported result, read alongside the ultimate view. Where an IFRS 17 risk adjustment is held, its operational share offsets part of that capital, for directly attributable expenses only.

### III.5.5 Worked illustration

A liability case shows how such an effect is modelled and how it moves along the contract chain. Where a claimant offers to settle within the policy limit and the offer lapses through weak claims handling, the award can exceed the limit, and extra-contractual damages and defence costs follow. The part within the limit stays underwriting risk. The part above it is modelled as an additive effect on the claims variable of the claims-handling team: a trigger whose probability depends on the team's state at the gate where offers are assessed, and a size drawn from the distribution of awards above limits, which depends on the legal environment. Applied gross, the effect passes through the existing reinsurance. Where the treaty covers extra-contractual and excess-of-limit losses, the share recovered is insurance risk for the reinsurer and the share retained is operational risk for the insurer; for the reinsurer, the cedant's claims-handling state is a condition of its own exposure (I.2). Such awards sit in the tail, rise together when the legal environment shifts, and do not diversify with the insurer's volume.

## III.6 What holds over time

Each result of the Introduction holds under conditions the method states, and each can fail.

| Result | Holds where | Fails where |
|---|---|---|
| Separation | Past operational effects are identified and relocated with evidence, and parameter and operational risk are divided at a threshold fixed in advance (I.2, I.6) | Effects are not identified; they then stay in the insurance parameters and are not loaded again |
| Dependence from structure | Shared states are estimated from data and pass the tests of III.4 | Evidence is thin; dependence then carries the uncertainty of the loadings and the inherited weight, and the tests can reject it |
| Compounding | The product form and shared states carry the interactions | Material interactions beyond the multiplicative are not found |
| Mean and tail | The plan is adjusted to the opening state, its margin is identified (II.2), and the floor applies in every simulated year | The plan or the opening-state estimate is unreliable |
| Nesting | Today's frequency-severity model enters as a single entity-level additive term with its existing aggregation (I.6) | The starting figure is changed before a refinement is shown as its own line in the capital walk |

The results are renewed each year. The annual review tests whether readings foreshadowed effects, recalibrates, and carries the evidence into the next run's priors (II.5).

The method fails, for a given insurer, where its readings do not predict its operational effects, which the annual review would show, or where the recovery test of Part V cannot recover a known truth from data of the kind the insurer holds.

Part III leaves the result measured and its conditions stated. Part IV turns to what the insurer does with it: what to prioritise, how to treat it, and how to monitor it.

---

## Terms and notation

*Terms are defined where first used; this list collects them.*

**Named variable.** A variable the capital model already simulates or projects, such as claim frequency, severity, a recovery, legal expense, premium or a provision.

**Exposure.** The named variables on which a condition can act, as the capital model already simulates them.

**Indicator.** An observable measure, such as a key risk indicator or performance measure. Once it has been shown to predict operational effects, it is admitted as a proxy for the state.

**Traffic-light rating.** A status rule that summarises one or more indicators against thresholds set by management. It is a coarse, probabilistic reading of the state, not a measurement of it.

**Operational state.** How well a team is operating: the levels of its four conditions, taken together as a set rather than combined into one number, each on a bounded scale and simulated over time. The team is the unit that holds a state. States persist from month to month and pass from one level to the next.

**Condition.** One dimension of a team's operational state, with its own level. A system or third-party provider that several teams rely on is not a condition of any one team: it holds a state of its own in their shared environment, which each of them inherits in part.

**Loading.** The proportional or additive effect a state has on a named variable, large only where a weak state meets a large exposure.

**Operational effect.** The difference between a variable with and without the loading. Its expected value is already in the budget.

**Operational risk.** The deviation of the operational effect from that expected value. It has two sources: the state moving away from its opening level during the period, and the effect varying within a given state.

**Underlying risk.** The insurance, market and credit risk of the exposures the insurer has chosen. Parameter uncertainty, the error in estimating the parameters of those risks, is kept separate from it (Result 1; Part I).

**Budget (business plan).** The plan the insurer has committed to, to Lloyd's, a regulator or its shareholders, depending on the purpose of the capital; the two terms are used interchangeably. Its operational part, earned, restated to actual volume and taken at the opening state, is the mean (Part II).

---

## References cited so far

Berquist, J. R., and R. E. Sherman. 1977. "Loss Reserve Adequacy Testing: A Comprehensive, Systematic Approach." *Proceedings of the Casualty Actuarial Society* 64: 123–184.

Brehm, P. J., et al. 2007. *Enterprise Risk Analysis for Property & Liability Insurance Companies*, chap. 4, "Operational and Strategic Risk." New York: Guy Carpenter.

Kelliher, P. O. J., et al. 2024. "Validating Operational Risk Models." *British Actuarial Journal* 29: e1.

---

# APPENDICES

The body of the paper sets out the method. These appendices set out what surrounds it: how its assumptions are set and calibrated (A), how an insurer moves to it from today's model (B), how it is governed and validated (C), how it is run and recorded (D), and a summary of its rules (E). Where they describe roles or frequencies, they give a reference arrangement, not a prescribed organisation; where they list records, they mean records already held, and nothing here asks an insurer to collect new data before it starts.

## Appendix A. Assumptions and Calibration

**A.1 The state scale.** Each condition is placed on a latent scale in standard units, measured across a reference population of teams. The seven levels are bands of that scale, not equal steps.

| Level | Band on the latent scale (standard deviations) | Share of the reference population |
|---|---|---|
| 1 | below about −2.1 | about 2% |
| 2 | about −2.1 to −1.3 (centred near one-in-twenty) | about 8% |
| 3 | about −1.3 to −0.5 | about 22% |
| 4 | about −0.5 to +0.5 (the average; the base level) | about 38% |
| 5 | about +0.5 to +1.3 | about 22% |
| 6 | about +1.3 to +2.1 (centred near one-in-twenty) | about 8% |
| 7 | above about +2.1 | about 2% |

Each level other than 4 carries its own estimated loading, so the width of a band has no meaning for the loading.

**A.2 The reference population.** For one insurer, the reference is its own teams pooled over time. Pooling teams into a department, and the choice of reference, are boundaries of the model, not of the operation: pooling is not allowed to hide a weak team. A reference built only from teams and insurers that have survived understates how weak an operation can become, and the calibration should allow for that tilt.

**A.3 Priors.** The owner's judgment is the prior: register heat-map scores, the loss log and existing scenario assessments supply its starting values. Frequency and severity each have their own prior and credibility weight.

**A.4 Estimation.** The state is estimated from the reading history by hidden-Markov filtering. The probability of each reading in each state, the reliability weight of each indicator and the transition matrices are estimated from monthly histories; sparse cells are handled through a generator matrix. The inherited weight *w* is estimated from how a team's indicators move together, and from outcomes where they allow. Loadings are estimated by a log-link regression of named variables on estimated states, so relativities are 1 + *k* and multiply across conditions, with team effects for credibility and a gradient-boosted challenger to find interactions, which are then added as named terms (Part III).

**A.5 Short histories.** Where histories are short, matrices are pooled across teams within a condition, transitions may be restricted to neighbouring levels, and reading probabilities are shared within a condition. Below a stated minimum history the prior is used alone and the frequency-severity term is retained. Weak data then shows as parameter uncertainty. A state whose readings have stopped, or lag what the team delivers, has its uncertainty widened rather than its last level carried forward.

**A.6 The plan as an assumption.** Where several plans exist, for Lloyd's, a regulator or shareholders, one is named for each capital purpose, and a reforecast does not reset the mean. The margin is identified when the plan is approved. The plan's own accuracy is back-tested against actual results, and any bias corrected, before the opening-state adjustment is applied.

**A.7 Behavioural proxies.** Drivers that cannot be seen directly can be read through proxies, each admitted only if it predicts: the share of errors found by the team itself rather than downstream; the rate at which corrected errors recur; the gap between a team's own rating and its estimated state; and the error rate in the months after a staff change, handover or system migration.

**A.8 Data quality.** Records and readings are tested before use, as any actuarial data would be. Accuracy: entries agree with the source systems and with the booked financial results. Completeness: the record covers the teams, periods and stages it claims to, and its gaps are known. Appropriateness: a reading measures what it is used for, under a definition that has not drifted (C.4). Readings are the weakest data in the model, since they are produced by the operation they read. Data that fail a test are not discarded but given less weight, and the shortfall shows as parameter uncertainty.

## Appendix B. Implementation and Transition

**B.1 Adoption path.** Adoption is results-neutral at the start and refined one step at a time. (1) Today's frequency-severity model is re-expressed exactly as a single entity-level additive term; the operational risk figure is unchanged. (2) Granularity is refined from entity to class to condition, still additive, redistributing the same total. (3) State dependence of the additive terms is introduced as reading histories allow. (4) Additive terms are converted to proportional loadings where evidence shows the effect scales with the variable. Each step is shown as a separate line in a capital walk from the opening figure.

**B.2 Migration.** Entries move across one at a time, in order of the register's own materiality, such as the residual heat-map score or the current capital contribution, with the order fixed in advance; because shared states make effects interact, the sensitivity of the attribution to that order is shown. While entries move across, the remaining frequency-severity block keeps its existing aggregation, its severity is rescaled so that its expected loss is conserved, and no entry sits in both places.

**B.3 Relocating past effects.** Relocation needs evidence: the state history, claim-level evidence, and, where one exists, a metric introduced when the weakness was found, which dates the affected periods and justifies relocating exactly that slice. Each relocation is a model change, made with a test that the opening figure is reproduced. Any change in the forward mean comes from today's state differing from the historical one and is evidenced as such; the plan and the reserving best estimate are unchanged. Relocation runs in both directions: where the history ran in a better state than today's, it raises the operational loading. For example, where the reserve-risk coefficient of variation observed in the insurer's own history is 20% and the market average is 15%, the insurer can hold the insurance part at 15% and model the difference as operational, loaded on the state, allowing it to reduce over time as the process changes or as the evidence supports. Whether to relocate is the owner's choice, made on how the operation is actually run.

**B.4 Existing processes.** Existing evidence is kept, not replaced. Scenario assessments become priors for loadings. The loss-event record is extended to effects absorbed in claims, recoveries and expenses, tagged to register entry and named variable. Control self-assessment ratings are readings from one source, counted as one signal and cross-checked independently. A three-level traffic-light rating is a coarse reading of the seven-level state.

**B.5 Teams over time.** Whether a team after a reorganisation is the same team is decided by a stated rule. Its history is split or merged under dated definitions, and a team with no history starts from the prior alone, with wide uncertainty.

**B.6 Parallel run and phase-in.** When the structure changes, whether at adoption, after a relocation or when the operation itself changes (a step added, a process redesigned, teams merged), the old and new structures are run in parallel on the same random numbers. The parallel run shows each step in the capital walk and produces the evidence of actual against expected for both. Parameters, not capital figures, are blended: in year *t* the loading is *k*<sub>*t*</sub> = *w*<sub>*t*</sub> *k*<sub>new</sub> + (1 − *w*<sub>*t*</sub>) *k*<sub>old</sub>, where *w*<sub>*t*</sub> is the lower of a schedule set in advance, for example a fifth a year over five years, and the credibility weight of the evidence for the new structure. This is the update of II.5 with the old model's parameters as the prior; blending parameters keeps one coherent distribution in each year, where averaging two capital figures would not. On a regulatory basis a fall in capital is phased in this way, while a rise is recognised in full at once unless the supervisor agrees otherwise, and any smoothing of a rise is disclosed. On an economic basis both directions can follow the schedule, with the unsmoothed figure shown alongside.

## Appendix C. Governance, Controls and Validation

**C.1 Roles.** Each judgment in the method has four roles. The owner proposes each connection between a register entry and named variables, and names its indicators. Actuarial translates it to base variables and to *k* or *K*. A committee approves it, together with the priors, tests and thresholds. An independent challenger, from the second line or validation, reviews it and supplies at least one reading per condition from outside the team. The organisation chooses how to fill the roles. Internal audit, as the third line, reviews periodically that they operate as described.

**C.2 Model change.** Adoption, each relocation, each new loading and each change to an approved prior, test or threshold is a model change under the insurer's model change policy. Each annual recalibration is logged with its effect on capital against the prior year's run.

**C.3 Capital basis.** On a regulatory basis, favourable operational deviation is floored at zero in every simulation; no management intervention beyond the reversion observed in history is assumed; and effects of reputation, tagged as separate register entries, are removed where the regime excludes them. On an economic basis, favourable deviation and an assumed intervention are allowed where evidenced and challenged, and are shown separately with their credibility weight. Levels relative to the insurer's own teams are reported with their reference, since they are not comparable across insurers. Capital under the method is compared with the prescribed or flat charge as a standing output.

**C.4 Controls on readings.** An indicator's meaning is set by convention and can drift while the number looks the same. Definitions are dated and series split at each change; each proxy is checked against an independent source; proxies are tested against the income statement, which a team cannot recolour; and the gap between a team's own rating and its estimated state is held by the independent challenger and reported, not used to penalise.

**C.5 Validation.** The method itself is validated on synthetic data where the truth is known (Part V): the model estimates states, loadings and capital from observable records only, and the estimates are compared with the truth. In use, the annual review tests actual against expected, the dependence tests of Part III check what shared states imply, and the plan and states are back-tested over several years. The yearly attribution of the actual result to volume, state, efficiency and underlying risk is the model's profit-and-loss attribution test: operational effects should explain departures from plan that would otherwise be treated as noise. Sensitivity tests show how capital moves with the key parameters, notably the inherited weight *w*, the loadings by level and the priors; stability tests show that results do not move between runs beyond simulation noise. This is not a validation guide (Kelliher et al. 2024).

**C.6 Documentation.** The documentation lets an independent expert follow and repeat the result. It sets out the bounds the insurer has chosen within the method (capital basis, reference population, granularity, cost of capital, schedules and thresholds); the values set within those bounds, each with its source, prior and credibility weight; each judgment, with its rationale, its range and the sensitivity of capital to it; and each change, with its effect on capital.

## Appendix D. Model Operation, Records and Reporting

**D.1 Run sequence.** Inputs are read; records are classified to register entries; states are estimated; the mean is set at the opening state; loadings are applied; the existing projection is run with and without them; capital is measured on the chosen basis; and the change from the previous run is analysed step by step.

**D.2 Inputs.** The method reads only records the insurer already keeps: the claims transaction and status log; claims triangles; the premium and billing ledger; the expense ledger; staff data; indicator values; the log of detected errors; dashboard and heat-map scores; and the booked financial results.

**D.3 Frequency.** States are estimated monthly. The review of actual against expected is annual. A reading that crosses a threshold set in advance triggers an out-of-cycle review and restates the mean for the unexpired period. An illustrative reporting cycle is a monthly internal view of estimated states, a quarterly committee view of states against target and of actual against expected, and an annual view with the recalibration, proxy changes and gap register.

**D.4 The record.** Each operational effect has one record, kept append-only and built from existing logs, with fields not held estimated or left open: the register entry and the stage where it arose; the variables and entity it moved; the date it occurred, estimated where only detection is seen, and the date it was detected; its status, from detected and estimated to corrected, partly corrected or irrecoverable, and closed, with the amount at each step; and its current estimated ultimate. Corrections are booked to the period of origin, with the gross error and its correction shown separately.

**D.5 Register attributes.** The added field is a small set of attributes per register entry: the teams and conditions it draws on; the named variables it reaches; an effect identifier, used for the double-counting check; the loading type, *k* or *K*; the indicators that read its state, with the role of each as driver or reading; a tag for accounting attribution; and a tag for reputation.

## Appendix E. Summary of Modelling Rules

| # | Rule | Where |
|---|---|---|
| 1 | No operational loading exists without a named variable in the capital model on which it acts | Introduction |
| 2 | Effects enter as proportional (*k*) or additive (*K*) loadings; other changes to parameters or structure are run as stress tests | I.3 |
| 3 | Each register entry sits in one place only: in the frequency-severity block or as a loading | I.6 |
| 4 | Each loaded variable is declared as calibrated at a stated level before it is loaded | I.6 |
| 5 | Relocation conserves the expected loss at the historical state | I.6 |
| 6 | Corrections are booked to the period of origin; gross error and correction are shown separately | I.5 |
| 7 | Records that fit no entry go to the gap register; the register is extended openly | I.5, II.5 |
| 8 | Loadings act on gross variables; reinsurance terms are applied afterwards | II.1 |
| 9 | Every loading is resolved to base variables; no base variable is moved twice for the same effect | II.1 |
| 10 | The mean is the plan adjusted to the opening state, taken as a distribution, with expected drift | II.2 |
| 11 | The state is the set of a team's four condition levels; there is no single team level in the model | II.3 |
| 12 | Level 4 is the base level, with zero expected loading; every other level has its own loading | II.3 |
| 13 | Each measure is either a driver of the state or a reading of it, never both | II.3 |
| 14 | Drivers enter with a one-month lag | II.3 |
| 15 | A measure that is also a named variable is not used in the same period to read the state that loads it | II.4 |
| 16 | Readings from one source count as one signal; each condition has at least one reading from outside the team | I.4, Appendix C |
| 17 | Data enter once; the prior, the test and its threshold are fixed in advance; revisions run only through the previous posterior | II.5 |
| 18 | On a regulatory basis, favourable operational deviation is floored at zero in every simulation | Introduction, Appendix C |
| 19 | A change to an approved prior, test or threshold is a model change | Appendix C |
| 20 | When the structure changes, parameters are blended at the lower of a set schedule and the credibility of the evidence; on a regulatory basis a fall in capital is phased in and a rise is recognised at once | Appendix B |

---

## Open items (remove before submission)

**To verify:** the NAIC 3% add-on wording; the Brehm et al. (2007) "fulcrum" attribution; the Berquist and Sherman (1977) citation details; typical terms of extra-contractual and excess-of-policy-limits reinsurance cover (III.3, III.4); the wording on the IFRS 17 risk-adjustment offset (III.4).

**To decide:** where the regulatory floor applies (the total operational deviation of each simulated year, or each entry); the line of business for the worked example; the order of the executive summary and contents against the CAS template; the spec alignments the paper now implies (state as team × condition, loadings *k* and *K* only, base and stressed matrices).

**To ask CAS:** whether the appendices count towards the 10,000-word limit; the policy on AI-assisted drafting; what the draft companion tool due with the first draft must contain.

Change history: kept by the author outside this draft.
