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
