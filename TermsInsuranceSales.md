INDUSTRY: Insurance Sales
SCOPE: Life, Health, Property & Casualty (P&C), Medicare, Supplemental, Commercial Lines

=========================================================================================================================
ROLE / JOB TITLE                    COMMON PAY COMPONENTS (EARNINGS)                            PRIMARY USER-DEFINED INPUTS (VARIABLES)
=========================================================================================================================
Insurance Agent (Captive)           First-year commission (FYC)                                 Annual premium ($),
                                    Renewal commissions                                        Commission rate,
                                    Persistency bonuses                                        Policy duration,
                                    Volume bonuses                                              Policies sold,
                                    Chargebacks                                                 Lapse timing

Independent Agent / Broker          Higher FYC than captive                                      Same as above +
                                    Lower or no renewals                                        Split %,
                                    Carrier bonuses                                             Carrier tier level

=========================================================================================================================
ROLE / JOB TITLE                    COMMON PAY COMPONENTS (EARNINGS)                            PRIMARY USER-DEFINED INPUTS (VARIABLES)
=========================================================================================================================
Life Insurance Agent                % of annualized premium                                      Annual premium,
                                    Multi-year residuals                                        Policy term,
                                    Persistency bonuses                                        Renewal rate,
                                    Advance commissions                                        Advance %

Health Insurance Agent              Per-policy commission                                        Monthly premium,
                                    Monthly residuals                                          Enrollment count,
                                    CMS bonuses (Medicare)                                     Star rating

Medicare Agent                      Enrollment commission                                       Plans enrolled,
                                    Residual per member per month (PMPM)                       Retention rate,
                                    Compliance penalties                                       Disenrollments

=========================================================================================================================
ROLE / JOB TITLE                    COMMON PAY COMPONENTS (EARNINGS)                            PRIMARY USER-DEFINED INPUTS (VARIABLES)
=========================================================================================================================
P&C Agent                           % of written premium                                         Written premium,
                                    Renewal commissions                                        Policy count,
                                    Loss ratio bonuses                                         Loss ratio %

Commercial Lines Agent              Higher premium policies                                     Policy premium,
                                    Tiered commission rates                                    Risk class,
                                    Carrier profit-sharing                                     Loss ratio

=========================================================================================================================
ROLE / JOB TITLE                    COMMON PAY COMPONENTS (EARNINGS)                            PRIMARY USER-DEFINED INPUTS (VARIABLES)
=========================================================================================================================
Agency Manager                      Override on downline agents                                  Team premium,
                                    Profit-sharing pools                                        Agency net profit,
                                    Volume bonuses                                              Total policies

District / Regional Manager         Overrides across agencies                                    Regional premium,
                                    Performance bonuses                                        Growth %

=========================================================================================================================
CORE INSURANCE PAY TERMS → MATHEMATICAL BEHAVIOR
=========================================================================================================================
Annualized Premium = Monthly Premium × 12
First-Year Commission (FYC) = Annualized Premium × Commission %
Renewal Commission = Premium × Renewal %
Residual = Recurring commission paid per active policy

=========================================================================================================================
COMMON COMMISSION FORMULAS
=========================================================================================================================
Life Insurance Example:
Annual Premium = $1,200
Commission Rate = 90%
FYC = $1,080

Renewal (Year 2+):
Renewal Rate = 10%
Renewal Pay = $120/year

Health Insurance Example:
Monthly Premium = $400
Commission = $20 PMPM
Annual Residual = $240

=========================================================================================================================
ADVANCES, CHARGEBACKS & CLAWBACKS (CRITICAL)
=========================================================================================================================
Advance = Upfront payment against future commissions
Chargeback = Commission reversal if policy lapses early

Typical Rules:
- Lapse < 6 months → 100% chargeback
- 6–12 months → prorated chargeback
- 12+ months → vested (no clawback)

=========================================================================================================================
VESTING & OWNERSHIP LOGIC
=========================================================================================================================
Vesting determines whether agent keeps renewals after termination.

Common vesting schedules:
- 0% vested < 1 year
- 50% vested at 2 years
- 100% vested at 3–5 years

=========================================================================================================================
TIME SEMANTICS (EXTREMELY IMPORTANT)
=========================================================================================================================
Earned:
- Policy issue date
Paid:
- Monthly or quarterly
Reversed:
- Upon lapse or non-payment

Residuals may last:
- 1 year
- Life of policy
- Until termination

=========================================================================================================================
COMMON INSURANCE METRICS WORTHLEVER MUST KNOW
=========================================================================================================================
Annual Premium
Monthly Premium
Commission %
First-Year Commission (FYC)
Residual PMPM
Policy Count
Persistency Rate
Lapse Rate
Chargeback Amount
Vesting %
Carrier Bonus Thresholds
Loss Ratio (P&C)
Enrollment Count

=========================================================================================================================
AMBIGUITY TRIGGERS (MUST PROMPT USER)
=========================================================================================================================
- Are commissions advanced or paid as-earned?
- What is the chargeback window?
- Are renewals vested?
- How long do residuals last?
- Are bonuses paid on volume, premium, or persistency?
- Are Medicare commissions capped by CMS rules?
- Does termination for cause forfeit renewals?

=========================================================================================================================
WHY INSURANCE IS LLM-CRITICAL
=========================================================================================================================
- Multi-year math impossible to eyeball
- Excel calculators are common but brittle
- Chargebacks cause emotional disputes
- Users upload screenshots constantly
- Heavy comparison culture between carriers
