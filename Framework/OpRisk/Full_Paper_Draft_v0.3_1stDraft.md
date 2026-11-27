# When the Dashboard Turns Amber
## How Operational Risk Emerges from Operational State

### Author: Kok Pian Gew, AIA C.Act
### Version: Full paper draft v0.2 (Abstract and Introduction only)
### Year: 2026
### Status: Working draft for the 2026 CAS Risk Call (first full draft due 1 February 2027)

*Working title, taken from the proposal. This paper is written in a personal capacity on the author's own time and equipment, from synthetic data. The views are the author's own.*

**Keywords:** operational risk; operational state; capital modelling; property and casualty insurance; loading; dependence; budget; actual versus expected

---

# Abstract

Insurers budget for the cost of running their operation, yet operational risk is usually measured as a flat charge or a standalone loss distribution that sits beside the risks it affects. Both can give insurers in very different operating conditions with the same capital. This paper proposes that no operational loading exists without a named variable in the capital model on which it acts. Operational risk is the deviation of the operational effect on which the variable from the amount the budget had already carries, and it rises as the operational state of the operating team deteriorates. States are simulated alongside the underlying risk, inferred from indicators insurers already report, and applied as proportional or additive loadings through the insurer's existing financial projection. The result separates operational from underlying risk, produces dependence from shared states, and reproduces today's frequency-severity capital exactly before any refinement. A synthetic worked example and open-source code are provided.

---

# INTRODUCTION

## Purpose

Before a catastrophe, the reinsurance team's dashboard is amber because experienced staff have left. After the catastrophe event, claims, reinsurance and finance team turn red together. Recoveries are collected in full, but only after seeral dispute that raises legal costs, slows subrogation and strains a broker relationship. None of this is booked as an operational loss but aborbed in the income statement as expenses. This excess over budget is absorbed as business-as-usual noise, although it changed the result in the year it mattered most.

Insurers already budget for the cost of running their operation, within operating expense and within their claims and recovery assumptions, often with a margin, much as an IFRS 17 risk adjustment sits above best estimate. Operational risk, as this paper uses the term, is how far the actual income statement may depart from that budget, beyond changes in volume.

Capital for that risk should meet three tests. It should be sufficient, free of double counting, and testable against experience. Sufficient means that it covers adverse deviation of the operational effect on the insurer's chosen capital basis; this paper uses a one-year 1-in-200 adverse deviation of the reported result, read alongside the ultimate view. 

Current methods meet these tests only in part. A flat charge, such as the NAIC's 3% risk-based capital add-on, can give insurers with materially different operating conditions the same charge. 

A standalone loss distribution joined to other risks by a copula sits beside the risks it affects, and the effect may then be hidden in a wider coefficient of variation or in a stated model limitation. 

The operational risk framework discussed by Brehm et al. (2007) treats operational risk as a separate component of economic capital, and calls the setting of the plan loss ratio the fulcrum of that risk. 

This paper takes the budget as the mean and models operational risk as the deviation from it.

Every risk enters through the operation, but not every risk is operational. Choosing an exposure creates the risk, and its uncertainty then belongs to the market or to nature. The operation's own part is the condition under which the insurer chooses, holds and delivers.

## The principle

The framework rests on one principle: **no operational loading exists without a named variable in the capital model on which it acts**.

As in a catastrophe model, an operational effect arises where an exposure meets a condition. The exposure is the set of variables the capital model already simulates. The condition is one dimension of the operational state of the team that produces or handles them. The team is the unit that holds a state. The systems and third-party providers it relies on enter as conditions of its environment, so every team that relies on the same system or provider shares that condition. Operational risk rises as a team's state deteriorates and falls as it improves. Because every number on the financial statement comes from an operation, the state acts as a layer of secondary uncertainty on each item the operation can move, driven by the shared state as a common shock. In principle, this is no different from applying claims inflation by class.

For any variable *X*:

$$\tilde{X} = X \prod_i (1+k_i) + \sum_i K_i, \qquad O = \tilde{X} - X$$

Each *k*<sub>*i*</sub> is a proportional loading from a condition *i*, one dimension of a team's operational state, and each *K*<sub>*i*</sub> an additive cost such as a dispute or a fine. *O* is the **operational effect** on *X*, whose expected value the budget already carries. Operational risk is the deviation of *O* from that expected value: a state-dependent effect on variables already in the capital model, not a separate loss distribution.

When a dashboard turns amber, the model can then show how unusual that state is and which variables it will reach, before any loss appears, so that finance, treasury and claims can prepare, and report, in advance.

## What the framework delivers

Five results follow from the principle, and together they answer the three tests.

1. **Separation.** Underlying risk, operational risk and parameter uncertainty become separate, and operational effects now implicit in insurance risk parameters become explicit, so nothing is counted twice.
2. **Dependence from structure.** Shared states produce the dependence, so correlation is an output to test, not an input to assume.
3. **Compounding.** Weakness in one condition amplifies another, so the tail reflects how conditions combine.
4. **Mean and tail.** The budget carries the mean and capital covers adverse deviation. A regulatory basis may floor favourable deviation at zero; an economic basis keeps it.
5. **Nesting.** The flat charge is a single constant loading, and frequency-severity is the additive case. Today's loss distribution, and its capital under the existing aggregation, is therefore reproduced exactly before any refinement, and every later change can be tested against it.

## Scope

This paper describes a modelling framework for operational risk in an insurer's capital model, and develops it for a property and casualty insurer or reinsurer.

It covers:

- the **operational effect**, the movement in any variable of the income statement, balance sheet or chosen capital basis that arises from the condition of the operation;
- the **operational state** of each team, with the systems and third-party providers it relies on entering as conditions of its environment, simulated alongside the underlying risk and inferred from the key risk indicators, performance measures and traffic-light ratings the insurer already reports;
- the **loading** that turns a state acting on an exposure into an effect on a named variable;
- the **financial result**, run through the insurer's existing projection with and without the loading, so that the difference is the operational effect;
- the **use of the model** across the risk control cycle, and a **worked example** on a synthetic insurer with open-source code.

The framework is proportional. Most insurers need only firm-level states on a few material variables, and detail is added only where review shows it changes the answer. The structural results hold at every level of detail.

The structure is not specific to insurance. An entity with no obligations bears no operational cost, which holds for an insurer, a bank or any firm. This paper works the case of an insurer.

## Non-Scope

This paper does not propose a replacement for regulatory capital formulas or reporting standards. It improves the operational input to a capital model and leaves the regime's architecture unchanged.

It does not measure underwriting, reserving, market or credit risk. It measures how operational conditions move the variables those risks produce. The grey-zone test is: if an exposure was chosen within appetite and process and the outcome was bad, that is underlying risk; if the process failed, it is an operational effect.

It does not treat volume as operational. A change in volume is not operational risk. Strategic decisions, such as the price of an acquisition, change the model's structure rather than a variable within it, and belong to stress testing. Tax is outside the loading scope, since capital is assessed before tax.

It does not prescribe how an insurer should organise or govern its operation. Where this paper refers to indicators, dashboards and controls, it does so as evidence of state and as a means of putting a capital value on a control.

It is a methodology, so it does not parameterise. It fixes the structure: what a state acts on, how an effect enters, and what counts as expected and as deviation. How an operation changes a loss is for the user to interpret and decide, including the effect of a new tool such as the use of AI, which variables it reaches, and by how much. The framework prescribes neither the drivers nor the loadings.

It is not a calibrated model. The worked example uses synthetic data, and its parameters are illustrative. Each connection between an entry in the risk register and a named variable is a judgment, as scenario parameters are today, and the framework provides the annual test against experience that keeps those judgments honest. It is not a validation guide, although it builds in the matters that validators of operational risk models must otherwise address by judgment, such as boundary losses and business-as-usual costs (Kelliher et al. 2024).

## Key terms

**Named variable.** A variable the capital model already simulates or projects, such as claim frequency, severity, a recovery, legal expense, premium or a provision.

**Exposure.** The named variables on which a condition can act, as the capital model already simulates them.

**Operational state.** The condition of a team, taken across all its dimensions, on a bounded scale, simulated over time. The team is the unit that holds a state. States persist from month to month and pass from one level to the next.

**Condition.** One dimension of a team's operational state. A system or third-party provider that several teams rely on enters as a condition of the environment of each of them, so they share it.

**Loading.** The proportional or additive effect a state has on a named variable, large only where a weak state meets a large exposure.

**Operational effect.** The difference between a variable with and without the loading. Its expected value is already in the budget.

**Operational risk.** The deviation of the operational effect from that expected value.

**Budget** The operational mean: the expected cost and effect of operating, earned over the period, restated to the actual volume at unchanged unit costs, and taken at the current state. It is carried in operating expense and in claims and recovery assumptions. Where the insurer's budget holds a margin, the margin is identified and is not part of the mean.

**Plan loss ratio.** The prior expected loss ratio used in reserving. It belongs to insurance risk and is distinct from the budget.

## Structure of the paper

The framework adds one field to the risk register and uses data insurers already collect. Parts I to III build and validate the model, following the identify and quantify steps of the risk control cycle. Part IV summarises its uses. Part V works an example.

**Part I: Identify and parameterise.** The owner of each register entry connects it to the variables in the capital model that it affects.

**Part II: Quantify, exposure and state.** The capital model's simulated variables are the exposure module. The operational state is the hazard module, a dynamic Bayesian network of drivers rather than a copula.

**Part III: Quantify, loading and financial result.** The loading is the vulnerability module. The financial module runs the existing projection with and without it, and the five results above follow.

**Part IV: Model use.** The model puts a capital value on each control, supports scenarios and risk appetite set on operational states, and splits each year's departure from budget into volume, condition and efficiency.

**Part V: Survey and worked example.** A short survey places current methods within the framework. The example re-expresses a synthetic multi-line insurer's existing frequency-severity model exactly, then adapts it step by step.

---

# PART I: IDENTIFY AND PARAMETERISE

## I.1 Why operational risk exists

An entity with no obligations bears no operational cost. Once it takes on its first obligation, it must run an operation to meet it, and that operation has a cost structure from the first activity: fixed costs, such as systems and premises; semi-fixed costs, which step with headcount or contracts; and variable costs, which scale with volume. A start-up bears set-up cost before any volume arrives. A book in run-off carries mostly fixed cost and little that varies with volume.

The business plan holds the expected value of these costs. Fixed and semi-fixed lines set the steady cost of operating, and variable lines move with volume, which is why a change in volume is not operational risk. Some lines are natural hedges: bonus accruals fall with profit, and equity compensation falls with the share price. Operational risk is the deviation from the plan, and much of it arrives as event-driven additive costs: recruitment and temporary staff after turnover, remediation and consulting after a control failure, fines and redress, the impairment of capitalised software after a failed project, or the cost of a stressed exit from a provider. The rest arrives through the variables that the operation produces, such as claims, recoveries and reserves.

A new line of business shows the split between the two. Before launch, the line exists only as an operation: a team, a system and a project budget. Once business is written, the uncertainty of the exposure is insurance risk, and the operation remains as the condition under which that exposure is chosen, held and delivered. Every risk enters through the operation, but only the operation's own part is operational.

## I.2 The boundary with other risks

The boundary is drawn by asking what failed. If an exposure was chosen within appetite, the process was followed and the outcome was still bad, that is underlying risk. If the process failed, or a decision was taken on information the insurer should have had, it is an operational effect.

Contract wording shows the test at work. Coverage that was intended and priced is underwriting risk. Coverage paid because the wording was weaker than intended is an operational effect on the claims variable. Where a court reinterprets a wording the whole market used, the shock belongs to the external legal environment, shared across the market, and it is operational only to the extent that the insurer's wording was worse than its peers'. A wording gap is also a common shock: it reaches every policy that shares the wording at once, across accident years and possibly across lines, and does not diversify with volume.

Parameter risk and operational risk divide at a credibility threshold. Before the evidence is credible, a wrong assumption is parameter risk. Once a sequential test of actual against expected would have flagged the gap, continuing to hold the assumption is a failure of the process that sets assumptions, and the deviation from that date is operational. The line is the same one accounting draws between a change in estimate and an error: whether the information was available and reliable.

Classification follows the balance sheet. A cedant's operational failure, such as a claims-handling error that inflates ceded losses, is insurance risk for the reinsurer, which models it within the business it assumes.

Strategic decisions, such as the price paid for an acquisition, change the structure of the capital model, meaning which variables exist and how they depend on each other, rather than a variable within it. They go to stress testing. The execution of an acquisition is different: advisers' fees, integration cost and a weakened opening state for the combined teams all act on named variables and stay in scope. Reputation stays in scope for the same reason. It reaches the capital model through named variables, such as lapses, new business, the price of reinsurance and collateral, even where a regulatory basis excludes it.

## I.3 The one added field

Every entry in the risk register already has an owner: a department, function or committee, which identifies the source of its condition. The framework adds one requirement. The owner connects each entry to the named variables in the capital model that it affects, and states how the effect enters:

- **proportional** (*k*), where the effect scales with the variable, such as leakage on claims;
- **additive** (*K*), a cost that does not scale with it, such as a dispute or a fine;
- **process parameter**, where the condition changes a parameter of the process that produces the variable, such as a settlement rate or the probability of a jump in claim frequency;
- **regime**, where the condition switches how a variable is produced for a period, such as a remediation programme.

The connection is many to many. One entry can reach several variables: the reinsurance team's dispute entry reaches recoveries, legal expense and claims. One variable can be reached by several entries. A wording entry connects to every line that uses the same template, which shows where assumed diversification between those lines is overstated.

Records that fit no entry are not discarded. They go to a gap register, which the annual review uses to test whether the register is complete.

Each connection is a judgment, as scenario parameters are today. The framework does not remove that judgment. It makes the judgment explicit, attaches it to a variable that can be observed, and tests it each year against experience (Part II).

## I.4 The starting point and past effects

Today's frequency-severity model enters unchanged as a single entity-level additive term, with its existing aggregation with other risks. The opening operational risk figure is therefore identical to today's; only structure and documentation change. From there the model is refined step by step as evidence allows (Part V). Each register entry sits in one place only, either in the frequency-severity block or as a loading, never both.

Past operational effects already sit in the data used to parameterise other risks. Leakage from a weak claims team raises mean severity in the history and widens its dispersion, so insurance-risk capital stays inflated after the weakness has been fixed. The framework allows such effects to be relocated to operational risk, much as a reserving actuary isolates a calendar-year effect or adjusts a triangle for a change in case reserve adequacy (Berquist and Sherman 1977). Relocation is not exclusion: the effect is modelled explicitly in operational risk, so total risk is conserved and only its attribution moves. It applies in both directions, since a deteriorating state relocates effects upwards too. A metric introduced when a weakness was found dates the affected periods, which justifies relocating exactly that slice. Whether to relocate is the owner's choice, made on how the operation is actually run.

## I.5 From proxy to state

The operational state is the risk factor in this framework: the true condition of a team. It cannot be measured directly or objectively, for three reasons. It is a condition, not a quantity. Its readings are produced by the operation being read, through self-assessment and the choices made in reporting. Its effects appear only after a lag, often when an error is detected downstream.

Pricing faces the same problem. Driving behaviour is the risk factor in motor insurance, and the insurer rates instead on age, vehicle and territory, the observable rating factors that predict it. Each rating factor is admitted because it predicts, and it is tested against experience.

The framework applies the same discipline. The state is read through observable proxies: the key risk indicators, performance measures and traffic-light ratings the insurer already reports. A proxy is admitted only if it predicts operational effects. Proxies from one source count as one signal, and each is cross-checked against an independent one, because a team that reports its own indicators can move them without changing its condition. So at the identify step, each owner names, alongside the variables an entry reaches, the indicators that read its condition. The state is then estimated, never observed. Part II sets out how the estimate is made, and the annual review tests each proxy as a pricing actuary tests a rating factor.

---

## Table of Contents

*To be generated once Parts I to V are drafted.*

---

## References cited so far

Brehm, P. J., et al. 2007. *Enterprise Risk Analysis for Property & Liability Insurance Companies*, chap. 4, "Operational and Strategic Risk." New York: Guy Carpenter.

Kelliher, P. O. J., et al. 2024. "Validating Operational Risk Models." *British Actuarial Journal* 29: e1.

---

## Drafting notes (remove before submission)

- Built from proposal v0.63. Wording is kept close to the proposal where the proposal is already settled; new material is limited to scope, non-scope and key terms, which are taken from the backlog (Scope guard, Proportionality tiers, Part I, Part III). Backlog sections used: *Scope guard*, *Proportionality*, *Part I — Why operational risk exists*, *Part III — What the model may admit*, *Paper format*.
- Format limits from the backlog: abstract at most 150 words; executive summary of one to two pages; two to ten keywords; Chicago author-date citations; at most 20 block equations.
- v0.2 (14 Nov 2026): removed the layout-source clause under the title (handover B); defined condition, unit, exposure, budget versus plan loss ratio, and sufficient (handover C1–C4). Items 5–8 of the 11 Nov findings (compounding, separation, dependence strength, nesting) not yet addressed.
- Lineage rule (author, 17 Oct 2026): the earlier framework and other lineage documents are internal reasoning only and are not cited or described here. The terms used are the backlog's.
- To verify before submission: the NAIC 3% add-on wording and the Brehm "fulcrum" attribution (both carried unchanged from the proposal, where they were checked against sources); "dynamic Bayesian network of drivers" in the Part II summary.
- Open: whether the Table of Contents and executive summary follow the current order (abstract, introduction with scope and non-scope, table of contents) or the CAS template; whether the key terms block stays in the introduction or moves to a glossary.
