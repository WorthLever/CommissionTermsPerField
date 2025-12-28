INDUSTRY: Real Estate Brokerage
SCOPE: Residential sales, commercial brokerage, team structures, brokers, mortgage-adjacent comp.

-------------------------------------------------------------------------------------------------------------------------
ROLE / JOB TITLE                     COMMON PAY COMPONENTS (WHAT THEY EARN)                         PRIMARY USER-DEFINED INPUTS (VARS)
-------------------------------------------------------------------------------------------------------------------------
Residential Real Estate Agent        % of Gross Commission Income (GCI)                              Sale price, Commission rate (%),
                                     Split with brokerage (tiered or cap-based)                    Gross commission $, Split %, Cap balance,
                                     Team split (if applicable)                                    Team split %, Referrals %, Closing count,
                                     Transaction fee deductions                                    Listings vs buyer sides, Volume/units,
                                     Performance bonuses                                            Annual production

Buyer’s Agent                        Same as agent, often team-based                                Buyer-side commission %, Team split %,
                                                                                                    Closings, Lead source (paid/free)

Listing Agent                        Same, may include listing bonus                                 Listings taken, Sale price, Commission %,
                                                                                                    Days on market bonus

Real Estate Team Lead                Override % on team production                                   Team GCI, Override %, Team size,
                                     Residual income                                                 Individual production

Showing Agent                        Flat per showing OR % of commission                             Showings, Closings credited, Flat per showing

Broker Associate                     Higher split / lower fees                                       Same as agent + reduced transaction fees

Managing Broker                     % of office GCI or profit share                                  Office GCI, Agent count, Override %,
                                     Overrides on agents                                             Compliance bonuses

Principal Broker                     Net profit share                                                Office net profit, Expense allocations

-------------------------------------------------------------------------------------------------------------------------
ROLE / JOB TITLE                     COMMON PAY COMPONENTS (WHAT THEY EARN)                         PRIMARY USER-DEFINED INPUTS (VARS)
-------------------------------------------------------------------------------------------------------------------------
Commercial Real Estate Broker        % of commission (often lower % but higher deal size)            Deal value, Commission %, Split %, Fees,
                                     Deal-based splits                                               Lease term length, TI allowances,
                                     Lease commissions over time                                     Annualized rent, Deal timing

Commercial Leasing Agent             Commission paid over lease term                                  Lease rate, Term length, Payment schedule,
                                                                                                    Paid upfront vs over time

Investment Sales Broker              % of transaction value                                          Cap rate, Sale price, Commission %,
                                                                                                    Closing timing

-------------------------------------------------------------------------------------------------------------------------
ROLE / JOB TITLE                     COMMON PAY COMPONENTS (WHAT THEY EARN)                         PRIMARY USER-DEFINED INPUTS (VARS)
-------------------------------------------------------------------------------------------------------------------------
Transaction Coordinator              Flat per closing                                                Closings handled, Flat fee

ISA (Inside Sales Agent)             % per deal sourced OR appointment bonuses                       Appointments set, Closings sourced,
                                     Lead conversion bonuses                                         Lead source quality

Referral Agent                       Referral % of commission                                        Referral %, GCI of deal

Mortgage Loan Officer (adjacent)     % of loan amount OR basis points                                 Loan amount, BPS %, Funded loans,
                                     Tiered BPS, volume bonuses                                      Pull-through rate

-------------------------------------------------------------------------------------------------------------------------
CORE REAL ESTATE PAY TERMS → MATH BEHAVIOR
-------------------------------------------------------------------------------------------------------------------------
Gross Commission Income (GCI): Sale Price × Commission %
Split: GCI × Split % (agent vs brokerage vs team)
Cap: Maximum amount paid to brokerage per year before 100% payout
Transaction Fee: Flat deduction per closing (−)
Desk Fee: Monthly flat deduction (−)
Override: % of subordinate agent GCI (×)
Referral Fee: % of GCI paid to referrer (×)
Residual: Ongoing % of downstream production (× over time)

-------------------------------------------------------------------------------------------------------------------------
TIER / CAP STRUCTURES (VERY COMMON)
-------------------------------------------------------------------------------------------------------------------------
Split Tier:
- Example: 70/30 until $30,000 cap reached → then 100%
- Math: 
  If brokerage_paid < cap:
     payout = GCI × agent_split
  Else:
     payout = GCI

Volume Tier:
- Example:
  0–10 deals → 70%
  11–20 deals → 80%
  21+ → 90%
- Must define: retroactive vs marginal (AMBIGUITY TRIGGER)

-------------------------------------------------------------------------------------------------------------------------
TIME & PAYMENT SEMANTICS (CRITICAL)
-------------------------------------------------------------------------------------------------------------------------
Earned: On closing date
Paid: 
- At closing
- At month-end
- Delayed if commission is paid in installments (commercial leases)

Reversals:
- Deal falls through before closing → no pay
- Commission clawback if refund/recission occurs

-------------------------------------------------------------------------------------------------------------------------
COMMON REAL ESTATE METRICS WORTHLEVER SHOULD RECOGNIZE
-------------------------------------------------------------------------------------------------------------------------
GCI: Gross Commission Income
Net Commission: GCI − brokerage fees − transaction fees
Cap Balance: Remaining amount before 100% payout
Sides: Buyer side = 1, Listing side = 1 (both = 2)
Average Sale Price
Commission Rate (%)
Lead Source ROI
Conversion Rate
Time to Close
Annual Production
Residual Income

-------------------------------------------------------------------------------------------------------------------------
AMBIGUITY TRIGGERS (MUST PROMPT USER)
-------------------------------------------------------------------------------------------------------------------------
- Whether split tiers are retroactive or marginal
- Whether referral fees apply before or after brokerage split
- Whether transaction fees apply per side or per transaction
- When commissions are paid (closing vs funding vs monthly)
- Whether caps reset annually or rolling 12 months
- Whether desk fees are deductible from commission or paid separately
