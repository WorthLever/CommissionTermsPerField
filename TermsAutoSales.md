INDUSTRY: Automotive Retail (Dealership)
SCOPE: Front-end sales + F&I + desk + service/parts. (One upload can include any subset.)

------------------------------------------------------------------------------------------------------------------------------------
ROLE / JOB TITLE                       COMMON PAY COMPONENTS (WHAT THEY EARN)                         PRIMARY USER-DEFINED INPUTS (VARS)
------------------------------------------------------------------------------------------------------------------------------------
New Car Salesperson                    % of Front-End Gross (FEG) or % of Gross/Profit                Units sold, Selling price, Cost, Trade ACV, Trade allowance,
                                       Flat per unit OR “Mini” per deal                               Add-ons, Pack, Spiffs, Bonuses, Chargebacks
                                       Volume bonus / stair-step bonus                               
                                       CSI bonus, appointment/show bonus                              

Used Car Salesperson                   Same as above, but heavy on:                                   Units sold, FEG per unit, Recon cost, Pack, ACV vs Allowance spread,
                                       FEG%, Mini, volume tiers, aged-inventory bonus                 Aged inventory days, Wholesale units, Trade spread

Internet Sales / BDC Rep               Pay-per-appointment set / shown / sold                          Leads, Calls, Appointments set, Appointments shown,
                                       Lead-to-show and show-to-sold KPI bonuses                      Sold units credited, CSI, Response time %

Sales Associate / Product Specialist   Flat per delivery + bonuses                                     Deliveries, Units, CSI, Add-on penetration

Sales Manager / Desk Manager           % of department gross OR % of pooled gross                      Dept gross, Total units, Gross per copy (GPC), Turnover rate,
                                       Unit-based bonus tiers; CSI gate; “net profit” share           Finance penetration, Back-end per copy

General Sales Manager (GSM)            % of variable gross / net profit share + KPI bonuses            Dept gross/net, Total volume, GPC, CSI, Expense control, Forecast accuracy

F&I Manager (Finance Manager)          % of Back-End Gross OR % of “Total Gross”                       Back-end gross, PVR (profit per vehicle retailed),
                                       Reserve (rate participation) + product commission              Product count, Product penetration %, Chargebacks/cancellations,
                                       Product bonuses: PVR tiers, penetration tiers                  Contracts sold (VSC/GAP/etc), LTV, APR spread

F&I Producer / Assistant               Flat per product + penetration bonus                             Products sold, Penetration %, Units, Chargebacks

Sales Closer / Floor Manager           Unit bonuses + gross spiffs                                     Units, Gross, Closes, CSI/Survey gate

Delivery Coordinator                   Flat per delivery; CSI gate                                      Deliveries, CSI

------------------------------------------------------------------------------------------------------------------------------------
ROLE / JOB TITLE                       COMMON PAY COMPONENTS (WHAT THEY EARN)                         PRIMARY USER-DEFINED INPUTS (VARS)
------------------------------------------------------------------------------------------------------------------------------------
Service Advisor                        % of Labor Gross OR % of Total Gross (labor+parts)             Repair orders (RO count), Labor sales $, Labor gross $,
                                       Flat per RO + ELR bonuses + hours sold bonuses                  Hours sold, Effective Labor Rate (ELR), Parts sold $, Parts gross $,
                                       CSI gate; maintenance plan spiffs                               Menu penetration %, Upsell count, Warranty mix %, Comebacks

Service Writer (same)                  Same                                                            Same

Service Manager                        % of service dept gross/net + KPI bonuses                       Dept gross/net, ELR, Hours sold, CP vs warranty mix,
                                       Expense control + CSI gate                                       Tech efficiency/productivity, RO count

Technician (flat rate)                 Flat-rate hours × rate; bonus for efficiency/productivity       Hours flagged, Flat rate $, Efficiency %, Comebacks,
                                       Spiffs for certifications/teams                                 Warranty hours, Skill level, Production bonus

Parts Counterperson                    % of parts gross or commission on sales                         Parts sales $, Parts gross $, Lines, Fill rate,
                                       Wholesale bonus                                                  Obsolescence returns

Parts Manager                          % of dept gross/net + turns/obsolescence KPI                    Dept gross/net, Inventory turns, Obsolescence $, Fill rate

BDC Manager                            KPI bonus pool                                                   Team appointments, shows, sold, response time, closing %

Sales Trainer / Mentor                 Flat + overrides                                                 Units, Gross, Trainee production

------------------------------------------------------------------------------------------------------------------------------------
TERM → MATH BEHAVIOR MAP (WorthLever “abilities”)
(Use this to power a glossary-driven compiler: detects term, chooses operator, asks user ONLY when ambiguous.)
------------------------------------------------------------------------------------------------------------------------------------
+ ADDITIVE ( + ):
- bonus, spiff, flat, per-unit, per-RO, commission, incentive, manufacturer bonus, volume bonus, stair-step bonus, CSI bonus (if “paid if met”)
- guarantee (if “you will be paid at least $X”)

- SUBTRACTIVE ( − ):
- deduction, chargeback, cancellation chargeback, clawback, policy chargeback, reserve chargeback (if defined as repayment), advance repayment
- pack (often subtracts from front-end gross before commission), recon charge, split charge

× MULTIPLICATIVE ( × ):
- commission rate %, percent of gross, payout %, factor, multiplier
- performance multiplier (CSI factor, penetration factor, efficiency factor)

÷ DIVISIVE ( ÷ ):
- split deals (e.g., 50/50 split): payout = payout_total ÷ split_count OR payout_total × split_percent
- pool distribution: pool ÷ eligible_people OR weighted shares

TIER / STEP FUNCTION:
- tier, bracket, band, stair-step, volume tier, PVR tier, penetration tier
- behavior must be labeled: marginal vs retroactive vs unknown (prompt if not stated)

THRESHOLD / GATE (IF/THEN):
- “must meet”, “eligible if”, “only if”, “paid when”, “CSI gate”, “minimum performance”, “cap”
- if gate fails, component = 0 (or reduced) — prompt if not explicit

CAP / FLOOR:
- “cap” => min(component, cap_value)
- “minimum/mini” => max(component, mini_value)  (mini is common in car sales pay plans)

DRAW / ADVANCE / GUARANTEE (needs classification):
- draw (recoverable advance) => pay = max(earnings, draw) and track balance; future checks reduced until repaid
- guarantee => pay = max(earnings, guarantee) but not repaid (unless explicitly recoverable)

REVERSALS / TIMING:
- “paid on delivery”, “paid on funding”, “paid on contract” => time semantics
- “charged back if cancelled within X days” => reversal window + clawback rule

------------------------------------------------------------------------------------------------------------------------------------
AUTOMOTIVE-SPECIFIC METRICS & DEFINITIONS (common variables WorthLever should recognize)
------------------------------------------------------------------------------------------------------------------------------------
Front-End Gross (FEG): (Selling Price − Vehicle Cost) ± Trade/Fees adjustments − Pack (if used)
Back-End Gross: F&I profit (reserve + product profit − chargebacks)
Pack: dealer-defined amount reducing commissionable gross (commonly applied to deals)
Mini: minimum commission amount per deal if % gross would be too low
GPC (Gross Per Copy): gross per vehicle retailed (front, back, or total depending on plan)
PVR (Profit Per Vehicle Retailed): often used in F&I; can mean total F&I profit per unit or per retail unit
Product Penetration %: (contracts sold ÷ units financed/retail) × 100
Products Per Deal (PPD): products sold ÷ deals
Reserve: lender-paid compensation tied to APR participation; may be charged back if early payoff/cancel
Chargeback: reversal/repayment of prior paid comp if product cancels, loan unwinds, early payoff, etc.
CSI (Customer Satisfaction Index): survey score; often gates bonuses/commission tiers in sales & service
ELR (Effective Labor Rate): realized labor revenue ÷ hours sold/flagged (definition varies by shop) :contentReference[oaicite:0]{index=0}
Hours Sold / Flagged: billable technician hours credited to advisor/shop
Warranty vs Customer Pay (CP) Mix: affects gross and eligibility in some plans
Aged Inventory Bonus: extra incentive for selling units older than X days
Trade Spread: (Trade Allowance − ACV) impacts gross; sometimes penalized
Doc Fee / Addendum / Accessories: may be included or excluded from commissionable gross (AMBIGUITY trigger)
“Net” / “Net Profit”: ambiguous; must be bound to explicit formula in document or asked

------------------------------------------------------------------------------------------------------------------------------------
AMBIGUITY TRIGGERS (should become clarification questions if the pay plan doesn’t define them)
------------------------------------------------------------------------------------------------------------------------------------
- “gross”, “net”, “profit”, “department profit”, “commissionable gross”
- whether “pack” exists and whether it is deducted before commission
- whether doc fee / accessories / warranty profit are included in “front-end” or excluded
- tier type: marginal vs retroactive (stair-step programs often retroactive, but not guaranteed)
- when earnings are “earned vs paid” (delivery vs funding vs month-end)
- chargeback rules: window, % charged back, and whether it applies to reserve/products/whole deal
INDUSTRY: Automotive Sales & Finance
SCOPE: New Car, Used Car, F&I, Internet Sales, Desk, Management

===========================================================================================================
ROLE / JOB TITLE              PAY COMPONENTS (EARNINGS & DEDUCTIONS)              USER-DEFINED VARIABLES
===========================================================================================================
Sales Consultant (New)        Front-end gross commission                           Front-end gross ($)
                             Flat per unit (mini)                                 Units sold
                             Unit bonuses                                         Mini amount
                             Volume tiers                                         Tier thresholds
                             Spiffs (OEM / store)                                 Spiff $ per unit
                             Pack deduction                                       Pack amount
                             CSI bonus / penalty                                  CSI score
                             Draw against commission                               Draw amount

Sales Consultant (Used)       Higher front-end gross %                              Front-end gross
                             Age-based bonuses                                     Vehicle age (days)
                             Aged unit spiffs                                      Units sold
                             Pack (often higher)                                  Pack amount

Internet Sales Consultant     Per-lead flat                                         Leads sold
                             Appointment show bonus                                Show rate %
                             Sale conversion bonus                                 Close rate %
                             Backend participation (sometimes)                     Backend %

===========================================================================================================
ROLE / JOB TITLE              PAY COMPONENTS                                      USER-DEFINED VARIABLES
===========================================================================================================
Finance Manager (F&I)         Backend gross commission                              Backend gross ($)
                             Product penetration bonuses                           Products per deal (PPD)
                             Reserve commission                                    Rate spread
                             Flat per contract                                     Contracts funded
                             Chargebacks                                           Chargeback $
                             Volume bonuses                                        Monthly deals
                             Retro/marginal tiers                                  Tier mode
                             Compliance penalties                                   Audit failures

F&I Director                  Overrides on F&I managers                            Team backend gross
                             Store penetration bonuses                              Store PPD
                             Profit share                                           Net F&I profit

===========================================================================================================
ROLE / JOB TITLE              PAY COMPONENTS                                      USER-DEFINED VARIABLES
===========================================================================================================
Sales Manager / Desk Manager  Front-end gross override                              Total front gross
                             Used car gross override                                Used front gross
                             Volume bonus                                           Units
                             Net profit bonus                                       Store net profit

General Sales Manager (GSM)   Total store gross %                                   Total gross
                             Department profit share                                Dept net
                             Growth bonuses                                         YoY growth %

General Manager (GM)          Net store profit share                                 Store net profit
                             OEM performance bonuses                                 OEM scorecards
                             CSI / compliance modifiers                              CSI %

===========================================================================================================
CORE AUTOMOTIVE PAY TERMS → MATHEMATICAL BEHAVIOR
===========================================================================================================
Front-End Gross = Selling Price − Cost − Pack
Backend Gross   = F&I Product Profit + Reserve − Chargebacks

Commission (Sales) = Front-End Gross × Commission %
Commission (F&I)   = Backend Gross × Commission %

===========================================================================================================
PACK (CRITICAL & OFTEN MISUNDERSTOOD)
===========================================================================================================
Pack = Internal cost deduction before commission

Example:
Selling Price = $30,000
Cost          = $27,000
Pack          = $1,000

Front-End Gross = $2,000 (NOT $3,000)

===========================================================================================================
TIERED COMMISSION EXAMPLES
===========================================================================================================
Sales Volume Tier Example:

| Units Sold | Commission % |
|------------|---------------|
| 0–9        | 20%           |
| 10–14      | 25%           |
| 15–19      | 30%           |
| 20+        | 35%           |

Tier ambiguity:
- Retroactive (all gross paid at highest tier)
- Marginal (each unit tiered separately)

===========================================================================================================
COMMON SPFFS & BONUSES
===========================================================================================================
OEM Spiffs                = $ per model / trim
Aged Unit Bonus           = Extra $ if vehicle > X days
Weekend Bonus             = Flat $ per weekend deal
Perfect Survey Bonus      = Paid only if CSI = 100%
Manufacturer Stair-Step   = All-or-nothing payout

===========================================================================================================
DRAWS, CHARGEBACKS & RECOVERY
===========================================================================================================
Recoverable Draw:
Running Balance = Prior Balance + Draw − Earned Commission

Chargebacks:
- Early payoff (30/60/90 days)
- Product cancellation
- Reserve clawback

Chargebacks often:
- Apply to future pay
- Ignore prior month close

===========================================================================================================
TIME SEMANTICS
===========================================================================================================
Earned:
- On deal funding OR delivery (plan-specific)
Paid:
- Weekly / biweekly / monthly
Reversed:
- Chargeback window (30–180 days)

===========================================================================================================
COMMON AUTOMOTIVE METRICS (MUST BE VARIABLES)
===========================================================================================================
Units Sold
Front-End Gross
Backend Gross
Pack Amount
Commission %
Tier Thresholds
Mini Amount
Products Per Deal (PPD)
Reserve Amount
Chargebacks
CSI Score
Aged Inventory Count

===========================================================================================================
AMBIGUITY TRIGGERS (ALWAYS PROMPT USER)
===========================================================================================================
- Is pack deducted before or after commission?
- Are tiers retroactive or marginal?
- Do minis override gross %?
- Are chargebacks capped?
- Is CSI binary or weighted?
- Are aged bonuses stackable?
- Does backend count toward sales pay?

===========================================================================================================
WHY AUTOMOTIVE IS A CORE WORTHLEVER INDUSTRY
===========================================================================================================
- Most screenshot uploads online
- Gross math misunderstood by salespeople
- Pack hides real pay
- Tier mode radically changes income
- Backend & front-end interactions are complex
- Ideal for per-unit → month → year aggregation
