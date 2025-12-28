INDUSTRY: Mortgage & Loan Origination
SCOPE: Residential Mortgage, Refinance, HELOC, Commercial Lending, Consumer Loans

=========================================================================================================================
ROLE / JOB TITLE                    COMMON PAY COMPONENTS (EARNINGS)                            PRIMARY USER-DEFINED INPUTS
=========================================================================================================================
Loan Officer (LO)                   Basis points (BPS) per loan                                 Loan amount ($),
                                    Tiered volume bonuses                                      BPS rate,
                                    Draw against commission                                    Monthly volume,
                                    Per-loan flat fees                                         Number of loans,
                                    Quality / compliance bonuses                               Pull-through rate

Mortgage Loan Originator (MLO)      Same as LO, regulated under LO Comp Rule                     Same as above +
                                    Often capped commissions                                   Cap amount,
                                    Mandatory minimum wage offset                               Hourly wage

=========================================================================================================================
ROLE / JOB TITLE                    COMMON PAY COMPONENTS (EARNINGS)                            PRIMARY USER-DEFINED INPUTS
=========================================================================================================================
Senior Loan Officer                 Higher BPS tiers                                            Loan volume,
                                    Overrides on juniors                                       Team production,
                                    Leadership bonuses                                         Override %

Branch Manager                      Overrides on branch loans                                   Branch volume,
                                    Profit share                                               Branch margin,
                                    Performance bonuses                                        Growth %

Regional Manager                    Overrides across branches                                   Regional volume,
                                    KPI bonuses                                                Regional growth %

=========================================================================================================================
CORE MORTGAGE PAY TERMS → MATHEMATICAL BEHAVIOR
=========================================================================================================================
Basis Point (BPS) = 0.01%
Commission = Loan Amount × (BPS ÷ 10,000)

Example:
Loan Amount = $400,000
Commission Rate = 125 BPS
Commission = $5,000

=========================================================================================================================
TIERED COMMISSION STRUCTURES (VERY COMMON)
=========================================================================================================================
Monthly Volume Tiers Example:

| Monthly Funded Volume | Commission Rate |
|-----------------------|-----------------|
| $0 – $999,999         | 75 BPS          |
| $1M – $2.49M          | 100 BPS         |
| $2.5M – $4.99M        | 125 BPS         |
| $5M+                  | 150 BPS         |

Tier mode ambiguity:
- Retroactive (entire volume paid at highest tier)
- Marginal (each tier paid separately)

=========================================================================================================================
COMMON ADDITIONAL PAY ELEMENTS
=========================================================================================================================
Pull-Through Bonus       = Bonus if % of approved loans that close exceeds threshold
Quality Bonus            = Bonus for low defect / repurchase rate
Speed Bonus              = Faster-than-average closing time
Referral Fees            = Flat $ or % per referral (often capped)
Marketing Reimbursement  = Repaid expense offsets

=========================================================================================================================
DRAWS, GUARANTEES & RECOVERY
=========================================================================================================================
Recoverable Draw:
- Draw advances paid early
- Future commissions first repay draw balance

Non-Recoverable Draw:
- Guaranteed minimum pay
- Excess commissions paid on top

Draw Balance Logic:
Running Balance = Prior Balance + Draw − Earned Commissions

=========================================================================================================================
REGULATORY CONSTRAINTS (CRITICAL)
=========================================================================================================================
Loan Originator Compensation Rule (U.S.):
- Pay CANNOT vary by loan terms (rate, APR)
- Must be uniform per loan type
- Caps often enforced

WorthLever MUST treat these as:
Hard constraints, not optional logic

=========================================================================================================================
TIME SEMANTICS
=========================================================================================================================
Earned:
- Loan funding date
Paid:
- Per funding cycle (weekly / biweekly / monthly)
Reversed:
- Early payoff clawbacks
- Repurchase demands

Common Clawback Window:
- 90 days
- 6 months
- 12 months

=========================================================================================================================
COMMON MORTGAGE METRICS WORTHLEVER MUST KNOW
=========================================================================================================================
Loan Amount
Funded Volume
Commission Rate (BPS)
Number of Loans
Average Loan Size
Tier Thresholds
Pull-Through Rate
Draw Balance
Clawback Amount
Repurchase Rate
Cap Amount

=========================================================================================================================
AMBIGUITY TRIGGERS (MUST PROMPT USER)
=========================================================================================================================
- Are tiers marginal or retroactive?
- Are commissions capped monthly or annually?
- Is there a recoverable draw?
- When are commissions earned vs paid?
- What triggers clawbacks?
- Are refinances paid at a different rate?
- Are overrides excluded from caps?

=========================================================================================================================
WHY MORTGAGE IS LLM-CRITICAL
=========================================================================================================================
- BPS math is misunderstood constantly
- Tier mode changes pay dramatically
- Draws mask true earnings
- Compliance language is complex
- Users frequently upload screenshots of comp plans
