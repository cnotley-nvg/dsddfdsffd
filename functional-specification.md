# Pricing Engine — Migration Functional Specification
## End-to-End Flow: From Pricing Inquiry to Final Price

This document defines the behavior of the microservices-based pricing system step by step. Each step states what happens and how the logic relates to the current JDE system. Steps are categorized as:

- **Identical to the current JDE system**: the logic must produce the same results as the current JDE system
- **Optimized from the current JDE system**: the core business logic is preserved identically, but data access patterns may be improved
- **Redesigned**: the logic has been changed or replaced, with the new behavior defined in the requirements workbooks

For redesigned steps, the specific Excel workbook, worksheet, and section are cited.

**Current JDE source**: `B5521107.txt` (CAMSPriceEngineServer), `B5521007.txt` (CAMSCostEngine), `B5521621.txt` (McK_GuidanceEngine)

---

## STEP 1: Input Collection

**Migration Approach: Identical to the current JDE system**

The pricing inquiry requires the following inputs:

**Mandatory inputs:**

- **Customer Number**: the address book number of the customer requesting the price. This may be a Bill To, Ship To, or Patient number — patient resolution occurs in Step 2.
- **Item Number**: the short item identifier for the product being priced. If the item is not found in the item master, the system returns an error.
- **Price Date**: the effective date for the pricing inquiry. All date-sensitive lookups (contracts, price rules, limits, guidance) use this date to filter by effective and termination date ranges. If not provided, the system returns an error.
- **Unit of Measure**: the UOM in which the caller wants pricing output. All computed monetary values are converted from the item's primary UOM to this requested UOM in Step 23.
- **Order Quantity**: the quantity being priced. Used by the Cost Engine for quantity-based contract (QBC) tier eligibility evaluation (Step 6.4.4). Mandatory but defaults to 1.

**Optional inputs:**

- **Get Guidance Flag**: if set to Y, always calls the Guidance Engine (Step 14) for output regardless of whether a price rule is found. When not set, the Guidance Engine is only called when no price rule exists for the customer and item.
- **Ship To Address**: the ship-to customer address number. If provided and different from the Customer Number, identifies the physical delivery location used for rebate-side contract matching in the Cost Engine (Step 6).
- **Calling Context**: identifies the calling application and controls two distinct behaviors:
  - **Rounding precision** (applied in Step 24): determines how output monetary values are rounded:
    - `ORD_ENTRY` or blank — round all values to 2 decimal places (standard)
    - `NO_ROUND` — return all values without rounding (full precision)
    - `ROUND_FOUR` — round all values to 4 decimal places
  - **Auto-rule creation** (applied in Steps 13 and 21): when the calling context is `ORD_ENTRY`, the system may automatically create price rules for pricing consistency — specifically, if no price rule is found and guidance is used, a REP (30) margin rule is auto-generated (Step 13); and if Margin Base Pricing applies, the MBP record is created or updated (Step 21). For any other calling context, no write-back operations occur.
- **Return Process Ledger Flag**: if set, the system initializes the price ledger cache to record contract evaluation details for each tier evaluated during the Cost Engine calls. This enables the pricing inquiry UI to display the full audit trail of contract evaluation.

> Legacy: `CAMSPriceEngineServer` data structure D5521107

---

## STEP 2: Patient Handling

**Migration Approach: Identical to the current JDE system**

If the customer number is a patient (determined by checking the billing address type), then the system substitutes the patient's Bill To account number and uses it throughout all subsequent logic in place of the patient number. Otherwise, the system continues with the original customer number as provided in the inquiry.

Retrieve Customer Name, Bill To, PRCA, Business Platform, Market, Market Sub class, Billing Address Type, Department and Govt Company.

> Legacy: `I107_InitVar` — checks billing address type, resolves Bill To from F0101.AN81

---

## STEP 3: Parallel Retrievals — Group 1 (Account & Item Data)

All executed in parallel:

### 3.1 Retrieve PRCA's PCCA
**Migration Approach: Identical to the current JDE system**

The system looks up the PCCA (Price Class / Customer Assignment) for the given PRCA by querying the PCCA setup table (legacy F5521207) using the PRCA number with a relationship type of 'P' (PRCA). The query returns only records where the pricing date falls within the effective and termination date range. If a matching PCCA record is found, the system captures the PCCA address number. If no PCCA relationship exists, this is an error.

> Legacy: `CAMSGetPCCA` (B5521207) with callType='P'
> Verified: PccaSetupRepository query matches the current JDE WHERE clause

### 3.2 Retrieve Item Attributes
**Migration Approach: Identical to the current JDE system for existing attributes; redesigned to add Vendor Family (replacing Vendor Abbreviation)**

The system retrieves the product classification hierarchy for the item. Product Family, Product Category, Product Group, and Product Sub Category are retrieved using the same logic as legacy (legacy `RetrieveItemClassification`, N5521FAM, which reads from F5541TAG and F5541FAM). The Like Item Group is also retrieved identically to legacy (legacy `RetrieveItemGroup`, N5521431).

The modernization change is that Vendor Family Number replaces the current JDE Vendor Abbreviation field. In the current JDE system, loads and adjustments were keyed by Vendor Abbreviation; in the microservices implementation, they are keyed by Vendor Family instead. This affects how vendor-level adjustments are matched in the Adjustment Engine (Step 8).

> Legacy: `I107_InitVar` calls `RetrieveItemClassification` + item tag lookups
> **Change**: Vendor Family replaces Vendor Abbreviation per `Load Strategy.xlsx`, "Adjustments" sheet, Design Notes: "Replace vendor abbreviation column with vendor family — same for the corresponding record exclusion flag"

### 3.3 Retrieve Item UOM Conversion Factors
**Migration Approach: Identical to the current JDE system**

The system retrieves four UOM conversion factors for the item: sell-to-primary, primary-to-sell, buy-to-primary, and primary-to-buy. It queries the item-specific UOM conversion table (F41002) for a direct conversion between the requested units. If a branch-specific conversion exists, it takes priority over a generic (null branch) conversion.

If no direct row is found, the system attempts triangulation through a bridge UOM — for example, deriving `CS -> EA` by combining `CS -> BG` and `BG -> EA` from two separate F41002 rows. The triangulated factor is the product of the intermediate factors.

There is no fallback to any non-item-specific UOM conversion table. If the item-specific F41002 table has neither a direct row nor a triangulatable path for a required conversion, the system treats this as a data-integrity issue: it reports an error and stops processing. The pricing engine must not silently substitute `1` for a missing factor.

> Dev-confirmed 2026-04: triangulation required; no F41003 fallback; missing-row must hard-fail. See `docs/question-for-product-and-jde-dev.md` Topic 1 for the full answer thread.
> Legacy: `GetConversionFactorsFromUMToPri` (N5521UOM) uses F41002 table to get the conversion factors between Primary UOM to Sell/Buy UOM

### 3.4 Retrieve PRCA Attributes
**Migration Approach: Redesigned — new attributes that did not exist in the current JDE system**

The system retrieves customer segmentation attributes for the PRCA from a new PRCA table. These attributes did not exist in the current JDE system and are central to the redesigned price rule selection, adjustment engine, and price limit logic.

The four attributes retrieved are:

- **Organization**: identifies whether the customer belongs to the MMS or Cypress organization.
- **Segment**: the customer's business segment, such as Extended Care (EC), Ambulatory Care (AC), Enterprise (ENT), or E-Commerce (ECOM).
- **Market**: the customer's market classification (e.g., HIT, HME, HS), drawn from a set of approximately 15 defined values.
- **Customer Cluster**: a composite segmentation identifier (e.g., "EC_HME_1") derived from volume, wallet share, customer type, and other factors. There are approximately 115 defined clusters.

These attributes are used downstream in price rule selection (Step 10), price limit retrieval (Step 11), adjustment engine customer priority matching (Step 8), and guidance engine resolution (Step 14). In the current JDE system, the equivalent customer differentiation was handled through customer platform (EC/PC), market class, and market sub-class fields on the address book, which were less granular.

> **Requirement**: `Price Rule Table Layout.xlsx`, Sheet1, "Data Elements" section defines Organization, Segment, Market, and Cluster with their value sets.
> Also referenced in `Load Strategy.xlsx`, "CustomerGPO Adjustments" sheet, which uses these attributes for customer priority tiers.

### 3.5 Government Check
**Migration Approach: Identical to the current JDE system**

If the PRCA attributes indicate the customer is a government account (identified by the 86820 address book category code), the system performs two additional retrievals:

First, it retrieves the Government List Price for the item from the item base price table (F552140). This is the authoritative list price used as the basis for government discount-of-list pricing (rule types L and U in Step 19).

Second, it determines the customer's FSS (Federal Supply Schedule) eligibility by querying the FSS eligibility table (F552139) and the CAMS Customer table (F550301). The eligibility check involves looking up the customer's company and department, resolving the account through the government contract view, and checking whether the account has the 86820 category code. The result is a binary eligible/not-eligible determination that controls whether the isolated FSS pricing path is used later in Step 17.

If the customer is a government account, and there is no record found in List Price table then error out and stop processing.

If the customer is not a government account, both of these retrievals are skipped entirely and the system continues with the standard pricing path.

If the customer is a government account and FSS eligibility and there is no record found in FSS Price table then error out and stop processing.

> Legacy: `I107_FetchListPrice` (F554105), `CustomerFSSEligibilityStatus` (B5521CFE) which queries F552139 and F550301

---

## STEP 4: OIC Customer Check

> **Note**: The current JDE system has a special bypass for OIC customer types that skips the entire pricing pipeline and returns acquisition cost directly as the sell price. Confirm with the business whether OIC customer handling is needed in the microservices implementation.

---

## STEP 5: Retrieve Cost — Acquisition Cost

**Migration Approach: Identical to the current JDE system, with one exception — VIP Cost is ignored in the microservices implementation**

The system retrieves the acquisition cost for the item by querying the item base price table (legacy F554105). This includes virtual and physical distribution center (DC) resolution logic — if the item is sourced from a virtual DC, the system resolves it to the corresponding physical DC before looking up the cost.

The query returns three cost values: Acquisition Cost, Rebatable Cost, and VIP Cost. The Acquisition Cost and Rebatable Cost are used downstream in the Cost Engine (Steps 6 and 7) and in the pricing cost calculation (Step 16). The VIP Cost, which in legacy was used only for Extended Care McKesson Brand items, is returned but explicitly ignored in the microservices implementation.

The UOM conversion factor from Step 3.3 is applied to the acquisition cost to convert it to the primary UOM before it is used in subsequent calculations.

> Legacy: `ItemAcquisitionCost` (B554105) with `McKVirtualPhysicalDCLookup` for DC resolution, and `GetItemUoMConversionFactor` (B4000520) for UOM conversion of the cost

---

## STEP 6: Cost Engine — Retrieve Rebate Contract Cost (Bill To/Ship To)

**Migration Approach: Optimized from the current JDE system — the core business logic (contract selection, eligibility checks, cost assignment) must produce identical results; data access patterns may be improved (e.g., parallel queries, better indexing, AlloyDB optimization)**

This is the first of two Cost Engine calls. It determines the rebate-side contract cost using the Bill To and Ship To addresses. The Cost Engine is the most complex subsystem in the pricing pipeline — it evaluates all eligible contracts for the customer and item, determines the lowest effective cost, and assigns the appropriate contract cost for the rebate side.

### 6.1 Cost Engine Initialization

The Cost Engine begins by loading the context needed for contract evaluation from several JDE tables. It retrieves the item's QBC (Quantity-Based Contract) flag from the item tag table (F5541TAG) to determine whether enhanced QBC mode should be used — this affects how contract tiers are loaded and evaluated in the subsequent steps. It resolves the Ship To and Bill To addresses from the address book (F0101) and fetches the vendor master data for the item's vendor from the vendor master table.

> Legacy: `I07_InitVar` (B5521007 lines 2776-3138)

### 6.2 Retrieve Acquisition Cost (within Cost Engine)

The Cost Engine retrieves the acquisition cost and rebatable cost for the item using the same `ItemAcquisitionCost` function as Step 5. If the result was already retrieved in Step 5, it may use the cached value. This acquisition cost serves as the baseline against which contract costs are compared in the LEC computation (Step 6.5).

> Legacy: `I07_GetAcquisitionCost` calls `ItemAcquisitionCost` (B554105)

### 6.3 Contract Selection from LC2

The system queries the contract tier table (LC2) for all contracts that are potentially eligible for this customer, item, and pricing date. The query filters by effective date range and returns all matching contract tiers. The results are sorted by cost ascending, so when the system iterates through them, the first eligible contract encountered is the lowest cost option.

If enhanced QBC mode is active, additional contract tier caches are loaded to support quantity-based evaluation.

> KA NOTE:  This query has been optimized to use the enhanced Unified Query
> Legacy: `I07_SelectLC2` (B5521007 lines 5231-5715)

### 6.4 Contract Tier Loop

The system iterates through each contract tier returned from the LC2 selection (KA NOTE: used the enhanced Unified Query). For each tier, it performs the following checks in sequence. If any check fails, the tier is skipped and the next one is evaluated.

#### 6.4.1 Customer Eligibility Check (Inclusion/Exclusion)

For each contract tier, the system checks whether the customer is included in or excluded from the contract. This is a cache-based lookup that determines whether the customer (by address number) has been explicitly included or excluded from this specific contract tier. If the customer is excluded, this tier is skipped entirely and the system moves to the next tier.

> Legacy: `CAMSCustomerEligibilityCheck` (B5521070)

#### 6.4.2 Attribute-Based Eligibility

**Migration Approach: Identical to the current JDE system**

If the customer passes the inclusion/exclusion check from Step 6.4.1, the system performs an additional attribute-based eligibility check against the contract tier. This determines whether the customer qualifies for the contract based on their GPO membership, pool membership, and market attributes rather than a simple include/exclude list.

The system queries the customer eligibility by attribute table (F5521060) to find attribute-based eligibility records matching the contract ID and contract tier. For each record, it checks:

- **GPO membership**: whether the customer (by Bill To or Ship To address) is a member of the GPO specified on the eligibility record. This is checked via the GPO membership table (F5521055), matching the customer's address number against the GPO's member list along with GPO program and sub-program numbers.
- **Pool membership**: whether the customer belongs to a specific pool associated with the contract, also verified through F5521055.
- **Market specialty (payer)**: for certain contracts, the customer's market specialty code is checked against the payer's market specialty to determine eligibility.

The eligibility check also respects effective and termination dates on the attribute records, ensuring only currently active eligibility records are considered.

The result is binary — the customer is either eligible for this contract tier or not. If not eligible, this tier is skipped and the system moves to the next tier in the loop. The system supports both a cache-based mode (for performance when evaluating many tiers in sequence) and a direct query mode.

> Legacy: `CAMSCustEligibilityByAttribute` (B5521060), queries F5521060 (eligibility rules) and F5521055 (GPO/pool membership), with optional use of FV5521060 (SQL view joining the tables for optimized access)

#### 6.4.3 Contract Validation

**Migration Approach: Identical to the current JDE system**

The system validates the contract tier's data to ensure it is usable for cost computation. This performs three specific checks:

**Primary UOM validation**: The contract tier must have a valid (non-blank) cost primary UOM value. If the cost primary UOM is blank, the contract is invalid and produces error Y552104.

**UOM consistency check**: The contract tier's cost primary UOM must match the item master's primary UOM (F4101.UOM1). If they differ, the contract is flagged with error Y552119. This prevents cost comparisons between values expressed in different units of measure.

**QBC quantity range validation**: If enhanced QBC mode is active and the contract tier is a QBC contract, the system validates that the From Quantity and To Quantity fields are both non-zero and that From Quantity is not greater than To Quantity. Invalid quantity ranges produce error Y552129.

If any validation check fails, the system's behavior depends on the processing mode. In interactive Cost Inquiry mode (when the process ledger is requested), the contract is flagged with a warning (error code '1') but processing continues so that all contracts are visible in the inquiry application. For Price Inquiry, BA answer 9 confirms that a contract primary UOM mismatch must stop pricing with a business error instead of continuing to other eligible contracts.

> Legacy: `I07_ValidateContractInfo` (B5521007 lines 1542-1592)
> This is purely current JDE logic with no changes from the current JDE system. The same validation rules apply in the microservices implementation.

#### 6.4.4 Quantity Eligibility (QBC)

If the item is flagged as a Quantity-Based Contract (QBC) item (determined by a non-zero `itbnp1` field in F5541TAG), the system checks whether the order quantity falls within the contract tier's quantity range (From Quantity through To Quantity). This allows contracts to have different pricing at different quantity levels — for example, a lower cost per unit above a certain volume threshold. If the order quantity falls outside the tier's range, the tier is skipped for pricing and rebate purposes but may still be saved for informational QBC reporting.

Specifically, a QBC contract tier is eligible when: `FromQtyPrimaryUOM <= QuantityOrdered AND ToQtyPrimaryUOM >= QuantityOrdered`. Non-QBC contract tiers always pass this check.

> Legacy: The current JDE system has two QBC modes controlled by go-live flag `pfy55flg04` (F5521001):
>
> **Legacy QBC mode** (flag ≠ 'Y'): The SQL select in `I07_SelectLC2` (line 5438) pre-filters by `Y55FRQTY <= QuantityOrdered` at the database level, so only contracts with a From Quantity at or below the ordered quantity are even returned from the query. `I07_isQuantityEligible` returns TRUE unconditionally in this mode — the filtering was already done at the SQL level. This mode does not perform a full From-To range check.
>
> **Enhanced QBC mode** (flag = 'Y'): The SQL select loads ALL contract tiers regardless of quantity. `I07_isQuantityEligible` (B5521007 line 8843) then performs the explicit range check: `FromQty <= QuantityOrdered AND ToQty >= QuantityOrdered`. Tiers failing the range check are skipped for pricing/rebate but are still saved as the lowest-cost QBC contract via `I07_SaveLowestCostQBCCost` (line 8861) for informational output to the Pricing Engine. Enhanced mode also changes how the B5521307 Enhanced Cost Engine loads and caches contract tiers.
>
> **Legacy QBC mode is obsolete.** The go-live flag has been set to 'Y' in production, making enhanced QBC the only active mode. The microservices implementation should implement only the enhanced QBC behavior (full From-To range check at the application level, load all tiers from the database). The legacy pre-filter mode and its `I07_EnableEnhancedQBC` guard should not be replicated.

#### 6.4.5 Save Lowest Cost Contract

If the tier passes all eligibility checks, the system compares its cost against the lowest cost contract found so far. Because the tiers are sorted by cost ascending, the first eligible tier is always the lowest cost. The system tracks this contract as the current lowest cost candidate for use in the LEC computation (Step 6.5).

The system also separately tracks the lowest cost contracts by contract type — local contracts, GPO contracts, and primary GPO contracts — because the rebate cost assignment logic (Step 6.4.6) may need to compare between these types.

> Legacy: `I07_SaveLowestCostContract`, `I07_SaveLocalContractCost`, `I07_SaveGPOContractCost`, `I07_SavePrimaryGPOContractCost`

#### 6.4.6 Rebate Cost Evaluation

After evaluating all contract tiers, the system determines which contract cost to use for the rebate side. The selection follows a priority-based logic:

- If the manufacturer requires primary GPO affiliation and OR the customer is affiliated with the primary GPO, the system uses the primary GPO contract cost.
- If the customer is primary GPO affiliated (regardless of manufacturer requirement), the system uses the primary GPO contract cost.
- If a local contract exists, the system compares it to the GPO contract and uses whichever is lower.
- Otherwise, the system uses the lowest eligible contract cost from the tier loop.

The rebate cost reflects the actual contract relationship and is always based on the Bill To and Ship To addresses. Vendor contract exclusion checks are also performed — if a vendor has explicitly excluded certain contracts, those are removed from consideration.

The rebate cost contract selection follows the PRGPO-flag-driven priority logic:

- If the manufacturer or customer requires primary GPO affiliation (PRGPO flag 'Y'), the system looks for the customer's primary GPO contract or a local (LOC) contract
- If the PRGPO flag is 'Z', only GPO contracts matching the customer's primary GPO are considered
- If the PRGPO flag is 'L', only local (LOC) contracts are considered
- If the PRGPO flag is 'X', local contracts are preferred; if none, the primary GPO contract is saved but not directly assigned as the pricing cost (the pricing cost falls through to the LEC comparison)
- If no PRGPO restriction applies, the system uses the Lowest Effective Cost (LEC) — comparing the lowest eligible contract cost against the acquisition cost

> Legacy: `I07_RebateCostExist` (B5521007 lines 3299+), `I07_AssignRebateContractCost`, `I07_AssignRebateContractCostFromLEC`

#### 6.4.7 Pricing Cost Evaluation

The system determines the pricing cost — the contract cost that will serve as the base for sell price computation. In the current JDE system, the pricing cost included load (markup/adjustment) computed inline by the Cost Engine via `MMSPricingLoadServer`. In the microservices implementation, load computation has been moved to the Adjustment Engine (Step 8) and is applied separately in Step 16. The Cost Engine now returns the raw contract cost without load. Loads are added downstream in Step 16.

The pricing cost contract selection follows the same PRGPO-flag-driven priority logic as the rebate cost evaluation (Step 6.4.6), but operates independently and may select a different contract:

- If the manufacturer or customer requires primary GPO affiliation (PRGPO flag 'Y'), the system looks for the customer's primary GPO contract or a local (LOC) contract
- If the PRGPO flag is 'Z', only GPO contracts matching the customer's primary GPO are considered
- If the PRGPO flag is 'L', only local (LOC) contracts are considered
- If the PRGPO flag is 'X', local contracts are preferred; if none, the primary GPO contract is saved but not directly assigned as the pricing cost (the pricing cost falls through to the LEC comparison)
- If no PRGPO restriction applies, the system uses the Lowest Effective Cost (LEC) — comparing the lowest eligible contract cost against the acquisition cost

Vendor contract exclusion override: If a vendor has explicitly designated a specific contract via the vendor contract exclusion table (F552056), that designated contract takes priority over normal lowest-cost selection — even if it is not the lowest cost. This override is checked first on the rebate side (Step 6.4.6) before any PRGPO or lowest-cost logic runs. On the pricing side, the designated contract participates in the LEC comparison as part of the eligible contract pool.

The pricing cost and rebate cost may differ because they can select different contracts (e.g., the rebate side may use the vendor-designated override contract while the pricing side uses the LEC), and because the pricing cost is resolved using the PRCA/PCCA addresses (Step 7) while the rebate cost uses Bill To/Ship To addresses (Step 6).

> Legacy: `I07_PricingCostExist` (B5521007 lines 3756–3967) — in the current JDE system, calls `I07_AddLoadToPricingContractCost` (line 3737) which calls `I07_GetLoad` → `MMSPricingLoadServer` (B552115) to compute and add load inline. In the microservices implementation, this load step is removed from the Cost Engine; loads are computed in Step 8 and applied in Step 16.
> Vendor contract exclusion: `I07_IsExcludedContractExist` (line 4142) checks F552056 vendor contract exclusion cache. If a match is found, `I07_SaveVendorExcludedContractCost` (line 5003) saves the designated contract, and `I07_RebateCostExist` (line 3307) assigns it as the rebate cost, overriding lowest-cost selection.

### 6.5 LEC (Lowest Effective Cost) Computation

**Migration Approach: Identical to the current JDE system**

After the contract tier loop completes, the system computes the Lowest Effective Cost (LEC) by comparing the acquisition cost against the lowest eligible contract cost. The LEC determines which cost basis is used for subsequent pricing calculations — it answers the question: is it cheaper to buy this item at the acquisition cost or through the best available contract?

If the acquisition cost is lower than the lowest contract cost, the LEC is set to the acquisition cost and the output indicates that the cost source is acquisition-based (no contract was used). If the lowest contract cost is equal to or lower than the acquisition cost, the LEC is set to the contract cost and the output indicates that the cost source is contract-based. If no eligible contracts were found at all during the tier loop, the acquisition cost is used by default.

The cost source indicator is returned to the calling Pricing Engine so that downstream logic (such as load application and sell price computation) can differentiate between contracted and non-contracted pricing paths.

> Legacy: B5521007 lines 4689-4699 (LEC comparison), lines 1375-1384 (output assignment)

### 6.6 Virtual GPO Evaluation

If the customer's primary GPO affiliation is required (determined by a flag on the customer master record), the system evaluates whether the contract's GPO is a virtual GPO. A virtual GPO is a parent GPO that groups multiple child GPOs under a single umbrella.

The system first validates whether the GPO is virtual by checking the GPO master table (F5521030). If the GPO is virtual, it then checks whether the customer is a member of the virtual GPO by querying the membership records. If the customer is a member, the system uses the virtual GPO's parent contract instead of the original contract. If the customer is not a member, the virtual GPO contract is not used.

The system also resolves the GPO assignment based on the customer's primary affiliation. This involves looking up the customer's primary affiliated GPO from the affiliation table (F5521035) and, if the customer is affiliated, checking whether that GPO is a member of the contract's virtual GPO.

> Legacy: `CAMSValidateVirtualGPO`, `CAMSIsVirtualGPOMember`, `CAMSGetVirtualGPOMemberList` (B5521031), `I107_AssignGPOBasedOnPrimaryAffiliation`

### 6.7 UOM Conversion & Output

The system converts all cost output values to the requested UOM using the conversion factors retrieved in Step 3.3. This includes the rebate cost, pricing cost, acquisition cost, compensation cost, and load amounts.

It then maps the extended output fields, which include the contract IDs, contract tiers, contract types, GPO numbers, and CAPS GPO cross-reference numbers (looked up via `CAMSGetCAPSGPONumberXRef` from B5521100). All cost values are rounded to 2 decimal places before being returned.

> Legacy: `I07_ConvertToUOM` calls `GetItemUoMConversionFactor` (B4000520), `I07_CE_ExtedendOutputMapping` calls `CAMSGetCAPSGPONumberXRef` (B5521100), `I07_RoundValues`

### 6.8 Cost Engine Output (Rebate Side)

The Cost Engine returns the complete rebate-side result: Rebate Cost, Rebate Contract ID and Tier, Contract Type (GPO/LOC/MKT), Load amounts (contract and non-contract), LEC value and source flag, Acquisition Cost, Compensation Cost, and all extended output fields (manufacturer contract IDs, GPO numbers, CAPS cross-references).

---

## STEP 7: Cost Engine — Retrieve Pricing Contract Cost (PRCA/PCCA)

**Migration Approach: Optimized from the current JDE system — same as Step 6, core logic must produce identical results with potentially improved data access**

This is the second Cost Engine call. It follows the same 7-phase process described in Step 6 (initialization, acquisition cost, contract selection, tier loop with eligibility checks, LEC computation, virtual GPO evaluation, and UOM conversion), but the customer addresses used for contract matching are the PRCA and PCCA instead of the Bill To and Ship To.

The purpose of this separate call is to determine the pricing-side contract cost, which may differ from the rebate-side contract cost retrieved in Step 6. The rebate side reflects the actual customer relationship (Bill To/Ship To), while the pricing side reflects the pricing account relationship (PRCA/PCCA). A customer may have different contract eligibility depending on which address is used, so both calls are necessary. Specifically, the Ship To and PRCA may have different contract tier inclusion/exclusion records (F5521070), different GPO memberships affecting which GPO contracts qualify, and different branch/plants affecting the acquisition cost baseline. In the current JDE system, loads also differed between the two calls because the Cost Engine computed loads inline; in the microservices implementation, loads are decoupled from the Cost Engine and handled separately in Steps 8 and 16.

The output from this step includes the Pricing Cost, Pricing Contract ID and Tier, Contract Type, and applicable Load amounts. These values are used downstream in the sell price computation (Step 19) and the load application logic (Step 16).

---

## STEP 8: Retrieve Loads/Exclusions — Adjustment Engine

**Migration Approach: Redesigned — new table structures, new priority system, and new exclusion model replacing the current JDE load engine**

### 8.1 Load Exclusion Check

Before computing any load adjustments, the system first checks whether the PRCA has any active load exclusion records. This is a change from the current JDE system — in the current JDE system, exclusions were spread across two separate tables (a vendor item exclusion table and an admin fee exclusion table). In the microservices implementation, these are consolidated into a single load exclusions table.

The system queries the exclusion table by PRCA number for the pricing date. A record is considered valid only if its disable date is blank (meaning the record has not been soft-deleted) and the pricing date falls between the record's effective date and termination date. If multiple valid records exist for the same PRCA and date, this is treated as a data error — the system enforces that no overlapping records are allowed.

If a valid exclusion record is found, the system extracts four independent exclusion flags from it:

- **Exclude Contract Vendor Item** (Y/N): if Y, vendor-item loads on the contract side are suppressed for pricing cost
- **Exclude Non-Contract Vendor Item** (Y/N): if Y, vendor-item loads on the non-contract side are suppressed for pricing cost
- **Exclude Contract Admin Fee** (Y/N): if Y, admin fee (customer/GPO) loads on the contract side are suppressed for pricing cost
- **Exclude Non-Contract Admin Fee** (Y/N): if Y, admin fee loads on the non-contract side are suppressed for pricing cost

These four flags operate independently — each one controls a specific combination of load type (vendor-item or admin fee) and contract status (contracted or non-contracted). They are used in Step 16 when loads are applied to the pricing cost. Critically, these exclusions apply to the pricing cost side only. Loads are always applied on the rebate side regardless of exclusion settings.

If no valid exclusion record is found for the PRCA, all four flags default to N (no exclusion), meaning all loads are applied normally.

> **Requirement**: `Load Strategy.xlsx`, "Adjustment Exclusion" sheet:
> - "Consolidate the two existing exclusion tables (vendor item exclusion and admin fee exclusion) into one (label – Load Exclusions)"
> - "Remove exclusion setup by LPG... (simplification as we will no longer use LPGs)"
> - "Maintain four separate exclusion columns: vendor item contract exclusion YN, vendor item noncontract exclusion YN, admin fee contract exclusion YN, admin fee noncontract exclusion YN"
> - "Load exclusions apply to pricing cost only – always applied on the rebate side (i.e. always reflected in sales compensation cost)"
> - "valid record is identified as Disable Date is blank and Requested date should be between Effective from Date and Effective Thru Date"
> - "UI should not allow overlapping records with effective from date and effective thru date"

### 8.2 Vendor Item Adjustments (Additive)

The system retrieves vendor-item adjustment records to determine the load percentages (freight and standard, both contract and non-contract) to apply to the pricing cost. This is a redesign of the current JDE load computation — the current JDE system used vendor abbreviation for matching, while the microservices implementation uses vendor family instead.

Adjustments are resolved using a **single composite sort sequence** that interleaves four adjustment types with a customer specificity hierarchy. Each record in the adjustment table carries a Sort Sequence value (10–440) that determines its priority — lower values win. The system finds the best match (lowest sort sequence) **within each of the four additive adjustment type buckets** independently, then sums them.

> **Important**: The Vendor Item Adjustments table (Step 8.2) uses a different priority model than the Customer/GPO Adjustments table (Step 8.3). The Vendor Item Adjustments table has a single composite Sort Sequence column and does not have separate Customer Priority and Item Priority columns, Ship To / Bill To distinction, or GPO program/sub-program fields. Those features exist only in the Customer/GPO Adjustments table described in Step 8.3.

#### Adjustment Type Buckets (Additive)

The four adjustment types are **additive** — the system selects the best match from each bucket independently, then sums the results. Each bucket produces a freight adjustment and a standard adjustment, split between contract and non-contract rates.

- **Item (I)**: the most specific item-level adjustments. Can exclude universal, vendor family, and product category adjustments via exclusion flags.
- **Product Categories (C/F/G/S)**: product-classification-level adjustments. The most specific matching product category record is selected (Sub Category wins over Group, which wins over Category, which wins over Family). Records with a Vendor Family match take priority over records without. Can exclude universal adjustments, vendor family adjustments, and McKesson brand items.
- **Vendor Family (V)**: vendor-specific adjustments applied at the vendor family level with no product classification. Can exclude universal adjustments and McKesson brand items via exclusion flags.
- **Universal (U)**: the broadest adjustments — applies to all items by default with no vendor or product filter. Carries a McKesson Brand exclusion flag which defaults to Y, meaning universal adjustments are automatically excluded for McKesson brand items unless explicitly overridden.

The total vendor-item adjustment is: **Item + best Product Category + Vendor Family + Universal**, after applying the exclusion flags at each level.

#### Customer Specificity (within each bucket)

Within each adjustment type bucket, the system resolves the most specific customer match. The customer dimension has four levels, ordered from most specific (lowest sort sequence) to broadest:

1. **PRCA/PCCA** — a specific pricing account number (column: PRCA/PCCA)
2. **Market** — a market-level match (column: Market, e.g., "HME", "LAB", "SC")
3. **Segment** — a segment-level match (column: Segment, e.g., "EC", "PC")
4. **All Customer** — applies when no more specific customer match exists

All four customer levels carry the Organization attribute (e.g., "MMS/Cypress"), which must also match.

#### Product Category Granularity (within the Product Categories bucket)

Within the Product Categories (C/F/G/S) adjustment type, the product dimension has four levels of granularity, ordered from most specific to broadest:

1. **Sub Category (S)** — e.g., S00011
2. **Group (G)** — e.g., G003
3. **Category (C)** — e.g., C015
4. **Family (F)** — e.g., F01

Additionally, within each customer × product granularity combination, records with a **Vendor Family** populated take priority over records without a Vendor Family. For example, Sub Category + PRCA + Vendor Family (sort 50) beats Sub Category + PRCA without Vendor Family (sort 90).

#### Complete Sort Sequence

The full composite sort sequence from the Adjustments worksheet is:

| Sort | Type | Customer Level | Vendor Family | Product Level |
|------|------|---------------|---------------|---------------|
| **Item (I) bucket** | | | | |
| 10 | I | PRCA/PCCA | — | Item Number |
| 20 | I | Market | — | Item Number |
| 30 | I | Segment | — | Item Number |
| 40 | I | All Customer | — | Item Number |
| **Product Category (C/F/G/S) bucket** | | | | |
| 50–80 | S/G/C/F | PRCA/PCCA | Yes | S → G → C → F |
| 90–120 | S/G/C/F | PRCA/PCCA | No | S → G → C → F |
| 130–160 | S/G/C/F | Market | Yes | S → G → C → F |
| 170–200 | S/G/C/F | Market | No | S → G → C → F |
| 210–240 | S/G/C/F | Segment | Yes | S → G → C → F |
| 250–280 | S/G/C/F | Segment | No | S → G → C → F |
| 290–320 | S/G/C/F | All Customer | Yes | S → G → C → F |
| 330–360 | S/G/C/F | All Customer | No | S → G → C → F |
| **Vendor Family (V) bucket** | | | | |
| 370 | V | PRCA/PCCA | Yes | — |
| 380 | V | Market | Yes | — |
| 390 | V | Segment | Yes | — |
| 400 | V | All Customer | Yes | — |
| **Universal (U) bucket** | | | | |
| 410 | U | PRCA/PCCA | — | — |
| 420 | U | Market | — | — |
| 430 | U | Segment | — | — |
| 440 | U | All Customer | — | — |

The system evaluates each bucket independently: within the Item (I) bucket it finds the lowest sort match; within the Product Category (C/F/G/S) bucket it finds the lowest sort match; within the Vendor Family (V) bucket it finds the lowest sort match; and within the Universal (U) bucket it finds the lowest sort match. The four results are then summed (after exclusion flag processing) to produce the total vendor-item adjustment.

> **Requirement**: `Load Strategy.xlsx`, "Adjustments" sheet:
> - "The vendor-item Adjustments are currently both hierarchical and additive within the universal, vendor abbreviation, product category and item levels"
> - "Replace vendor abbreviation column with vendor family – same for the corresponding record exclusion flag"
> - "Add McKesson brand exclusion (yes/no flag) at universal, vendor family and product category levels. This flag will default to Y for Universal Adjustments (eliminates need for hard-coded logic)"
> - "The following Adjustment types are additive: Universal (U), Vendor Family (V), Product Categories (C/F/G/S), Item (I)"
> - Item-level: "can exclude universal and vendor family and prod cat"
> - Vendor Family-level: "can exclude universal and McKesson Brand"
> - Product Categories-level: "can exclude universal, vendor family and McKesson Brand - the most specific of the prod categories C/F/G/S is selected"
> - Customer hierarchy in the Adjustments sheet uses Organization, Segment, Market, and PRCA/PCCA attributes — it does NOT use the Ship To / Bill To distinction or GPO program/sub-program fields (those exist only in the Customer/GPO Adjustments table described in Step 8.3)

### 8.3 Customer/GPO Adjustments (Admin Fee)

The system retrieves Customer/GPO adjustment records (also referred to as admin fees) to determine the additional fee percentages applied on behalf of GPO memberships and customer-level agreements. This is a significant change from the current JDE system.

In the current JDE system, the Customer/GPO load table (F552136) was flattened daily by a batch process (R552137) into a denormalized table (F552137) at the Bill To and Ship To level, which the load engine read directly. In the microservices implementation, this daily flattening is eliminated — the adjustment engine reads the source data in real time from AlloyDB and resolves the correct record at query time.

#### Account Type Resolution

Before querying the Customer/GPO adjustment table, the system must determine the Account Type for the customer. The Account Type is resolved by looking up the Account Types (Admin Fees) table (legacy F552135) using two inputs derived from the PCCA or Ship To address:

1. **Business Platform**: derived from address book category code AC16. If AC16 = 'E', the platform is EC (Extended Care); otherwise the platform is AC (Ambulatory Care, formerly labeled PC / Primary Care).
2. **Market Sub Class**: the address book category code AC02 value from the same address.

The F552135 table maps each Business Platform + Market Sub Class combination to an Account Type code:

| Account Type | Business Platform | Market Sub Class (AC02) | Description |
|---|---|---|---|
| EC-HME | EC (AC16=E) | 06 | EC Home Medical Equipment |
| EC-OTH | EC (AC16=E) | *(any other)* | EC Other (catch-all for EC) |
| AC-LAB | AC (AC16≠E) | 35 or 38 | Ambulatory Care Lab |
| AC-SC | AC (AC16≠E) | 17 | Ambulatory Care Surgery Center |
| AC-OTH | AC (AC16≠E) | *(any other)* | AC Other (catch-all for AC) |

For Priority 10 (Ship To / PCCA) and Priority 20 (Bill To / PRCA) records, the Account Type column carries the literal value SHIPTO/PCCA or BILLTO/PRCA — the address number is used directly as the match key, bypassing the F552135 lookup. The F552135 Account Type lookup applies only to Priority 30–50 (Segment+Market GPO entries) and Priority 60–80 (ALL-CUSTOMER) records, where the customer is identified by their Account Type rather than a specific address number.

The determined Account Type is then passed to the Customer/GPO adjustment table as a filter to retrieve the matching GPO adjustment record.

> **Note**: Per a business decision (Chris K, Dec 5), the Account Type table is NOT being redesigned with the new Organization/Segment/Market structure. The existing Business Platform + Market Sub Class lookup is retained as-is because it aligns to Bill To and Ship To addresses, which is more appropriate for the business. The only changes are: (1) rename "PC" to "AC" (Ambulatory Care), and (2) add a new "ALL-CUSTOMER" account type.
>
> Legacy: `MMSPricingLoadServer` (B552115) derives Customer Platform from AC16 (lines 1080–1096) and Market Sub Class from AC02 (lines 1100–1113), then uses both as filter criteria in the F552115 select (lines 1495–1514). The Customer/GPO path passes `szMarketSubClass` from the address book's `abac02` to `CAMSCustomerGPOLoad4Comp` (line 2277).
> **Requirement**: `Load Strategy.xlsx`, "Account Type 56|AT" sheet — F552135 Account Types (Admin Fees) table defines the Account Type → Business Platform + Market Sub Class mapping

#### GPO Adjustment Selection

The system selects the most specific matching GPO adjustment record using a two-dimensional priority system with separate Customer Priority and Item Priority columns. Unlike the Vendor Item Adjustments table (Step 8.2), which uses a single composite sort sequence, the Customer/GPO Adjustments table has two independent priority axes that are evaluated together — the system sorts by Customer Priority ascending first, then by Item Priority ascending, and returns the first matching record:

**Customer Priority** (ascending — most specific wins):

- Priority 10: Ship To / PCCA — a specific ship-to or PCCA account number (Account Type = SHIPTO/PCCA)
- Priority 20: Bill To / PRCA — a specific bill-to or PRCA account number (Account Type = BILLTO/PRCA)
- Priority 30-50: Segment and Market-level GPO entries — the Account Type is resolved from F552135 (e.g., EC-HME, EC-OTH, AC-LAB, AC-OTH, AC-SC), combined with GPO number, program, and sub-program. The specific Customer Priority value (30, 40, or 50) is assigned per Account Type, not derived from a formula.
- Priority 60-80: ALL-CUSTOMER — a new account type that eliminates the need to load 5 separate records when the fee percentages are the same across all non-customer account types. The sub-priorities within ALL-CUSTOMER differentiate by GPO specificity: 60 = GPO + Program + Sub-Program, 70 = GPO + Program, 80 = GPO only.

**Item Priority** (ascending — most specific wins):

- Priority 10: Product Sub Category
- Priority 20: Product Group
- Priority 30: Product Category
- Priority 40: Product Family
- Priority 50: All product categories (none of the product category columns are populated)

#### Fee Extraction

Once the most specific matching record is found, the system extracts four fee percentages from it:

- **McKesson Brand Contract %**: the admin fee percentage applied to McKesson brand items on contracted sales
- **McKesson Brand Non-Contract %**: the admin fee percentage for McKesson brand items on non-contracted sales
- **All Other Contract %**: the admin fee percentage for non-McKesson brand items on contracted sales
- **All Other Non-Contract %**: the admin fee percentage for non-McKesson brand items on non-contracted sales

This is a simplification from the current JDE system, which had six buckets: Specialty Rx Contract/Non-Contract, Rx Contract/Non-Contract, and McKesson Brand Contract/Non-Contract. The Specialty Rx and Rx buckets have been removed — the microservices implementation only distinguishes between McKesson Brand and non-McKesson Brand items.

The appropriate percentage is selected based on whether the item is a McKesson brand item (determined by the item's sales group) and whether the transaction is contracted or non-contracted (determined by the Cost Engine output from Steps 6 and 7). These percentages are used in Step 16 when the admin fee adjustment is applied to the pricing and rebate costs.

> **Requirement**: `Load Strategy.xlsx`, "CustomerGPO Adjustments" sheet:
> - "Expanded to include new product categories with an option of 'all' categories"
> - "Expanded to include an all customer + GPO/Prog/Sub Program option — this account type sorts at the highest customer priority"
> - "Removing 'Specialty RX' and 'Rx' buckets"
> - "The contract and non-contract percents specified will only be for McKesson Brand vs Non-McKesson Brand items"
> - "allow zero entry to eliminate GPO Admin Fees from being applied"
> - "we should attempt to design this as a real-time read from load engine in GCP (i.e. do not flatten the data)"
> - "The load engine will need to sort loads using the Customer Priority (ascending) and Item Priority (ascending) order"
> **Requirement**: `Load Strategy.xlsx`, "Account Type 56|AT" sheet:
> - F552135 defines Account Type to Business Platform + Market Sub Class mapping
> - "Decision: do not want to redesign the Account Type with the new segment, market structure as that is aligned to PRCA and not Bill To and Ship To which is more appropriate for the business"
> - "Add a new Account Type — ALL-CUSTOMER so that the business does not have to load 5 records when the load percentages are the same across all 5 non-CUSTOMER account types"
> - "Replace all value referencing PC in above tables with AC — Ambulatory Care in lieu of Primary Care"

---

## STEP 9: Retrieve Margin Funding (Distribution Fee)

**Migration Approach: Identical to the current JDE system — the business decision was to keep the existing four-table structure and copy the function logic as-is**

The system retrieves margin funding information for the customer and item. Margin funding serves two purposes: it can provide a distribution fee (an additional charge) and it can optionally provide an override sell price. The legacy four-table structure and the computation logic are being preserved identically in the microservices implementation.

The system first resolves the customer and item attributes needed for matching. It looks up the customer's vendor program and manufacturer contract information, then queries the distribution fee customer attribute table (F5521611) and the distribution fee item attribute table (F5521612) to find matching records. The matching logic uses wildcard search — records with blank fields act as wildcards that match any value, while populated fields must match exactly.

Once matching attribute records are found, the system determines the distribution fee using one of two calculation methods:

- **Percentage of Cost (PERCOFCOST)**: the distribution fee is calculated as a percentage of either the contract cost (if the transaction is contracted) or the acquisition cost (if non-contracted). The contract vs non-contract percentage is selected based on whether a valid cost list ID exists for the transaction.
- **Minimum Margin (MINMARGIN)**: the distribution fee is calculated to ensure a minimum margin threshold is met. If the current margin already exceeds the minimum, no additional fee is applied.

The system also determines whether a margin funding override price applies. The override price is only computed for **contracted transactions** (where the transaction has not been excluded or treated as non-contracted) **and** only when the price formula on the F5521614 pricing attributes record is **CCPLUS** (Cost Plus) with a valid Cost List ID. If both conditions are met, the override price is calculated as: `ContractCost × (1 + Percentage / 100)` when the percentage is greater than zero, or simply the Contract Cost when the percentage is zero. The override price rule type is always set to 'C' (Cost Plus). If either condition is not met — the transaction is non-contracted, or the price formula is not CCPLUS, or no F5521614 record exists — no override price is produced.

When an override price is produced by the distribution fee function, the Pricing Engine then evaluates whether to apply it based on the current price rule level: if the level is above 16 (or the sell price is at least as high as the override price for level 6 items), the override price replaces the current sell price and the price rule level is reset (see Step 18 for the level-check and reset logic).

The margin funding computation is applied at the Ship To level — both the distribution fee and the optional price override are resolved for the specific ship-to customer.

The output includes: the Distribution Fee amount, the Override Price (if applicable, and only for contracted CCPLUS transactions), the Override Price Rule Type (always 'C' — Cost Plus), and the Override Cost Plus Percentage.

> Legacy: `DetermineDistributionFee` (N5521610), reads from F5521611 (customer attributes), F5521612 (item attributes), F5521613 and F5521614 (distribution fee configuration tables)
> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Features" sheet:
> - "Margin Funding: Keep — four tables / setup to manage margin funding distribution fee and/or margin funding price"
> - "Change 'minpercent' to 'minmaxpercent'"
> - "Margin funding is already applied at the Ship To Level — both for the distribution fee and the price"
> - "if margin funding price is found, return MF 20 as the price level"
> - "loads — should they be applied? No"
> - "limits — should they be applied? No"

---

## STEP 10: Retrieve Lowest Level Price Rule

**Migration Approach: Redesigned — new table layout with flexible priority-based selection replacing the current JDE hard-coded level system**

The system retrieves the single best-matching price rule for this pricing inquiry. This is one of the most significant changes from the current JDE system in the pricing engine — the current JDE system used a fixed set of price rule levels (levels 6, 7, 10, 15, 20, 23, 24, 25, 29, 30, 50, etc.) with hard-coded logic for each level, while the microservices implementation uses a redesigned table with a flexible priority-based selection mechanism.

The price rule table is queried using all available dimension fields from the customer, item, and contract context gathered in the earlier steps. The query filters for:

- **Active rules only**: the pricing date must fall within the rule's effective and termination date range, and the disable date must be blank (not soft-deleted)
- **Eligible price rule levels**: FSS (5), OV (10), COB (15), VM (25), and REP (30). Note that MF (20) is handled separately through the margin funding path in Step 9/Step 18, not through the price rule table.
- **Account type matching**: rules are matched to the appropriate account — PRCA (account type 30), Bill To (account type 20), or Ship To (account type 10). Rules with no account type (null) match all accounts.
- **Customer attribute matching**: Organization, Segment, Market, and Cluster fields on the rule are compared against the PRCA attributes retrieved in Step 3.4. A blank or null field on the rule acts as a wildcard, matching any value.
- **Item attribute matching**: Product Family, Product Category, Vendor Family, Like Item Group, and Item Number are compared against the item attributes from Step 3.2. Blank fields act as wildcards.
- **Contract type matching**: if the Cost Engine returned a contracted result (GPO, LOC, or MKT), the rule's contract type must match that type or be set to "ALL". If the Cost Engine returned a non-contracted result, the rule's contract type must be "NON-CONT" or "ALL".
- **Sales grouping matching**: the rule's sales grouping (e.g., McKesson Brand identifier) is compared against the item's sales group. Blank fields act as wildcards.

From all matching rules, the system selects the single best match using the following sort order, and returns only the first result:

1. **Price Rule Level** (ascending) — lower level numbers take priority. An FSS (5) rule always wins over a COB (15) rule, which wins over a VM (25) rule, which wins over a REP (30) rule.
2. **Account Type** (ascending) — Ship To (10) is most specific, then Bill To (20), then PRCA (30).
3. **Customer Priority** (ascending) — the most specific customer match wins.
4. **Sales Grouping** (specific before global) — rules with a specific sales grouping sort before rules with no sales grouping.
5. **Item Priority** (ascending) — the most specific item match wins (Item before Like Item Group before Vendor Family before Product Category before Product Family).
6. **Contract Type** (exact match before global) — a rule matching the exact contract type (e.g., "GPO") sorts before a rule set to "ALL".
7. **Contract Priority** (ascending) — within the same contract type, lower contract priority wins.

The selected rule returns: the price rule level, the rule type (M for Margin, C for Cost Plus, F for Fixed, L for Discount of List, U for FSS Default), the percentage or amount, the Apply Load to Price flag (Y/N — determines whether load adjustments from Step 8 should be applied to the pricing cost before sell price calculation; see Step 16.2), the Use Cost at ST/BT flag (Y/N — determines which cost basis to use for sell price calculation; Y = use Ship To / Bill To cost from the rebate-side Cost Engine call, N = use PRCA/PCCA cost, Bill To's PCCA cost, or Ship To cost depending on the Account Type; see Steps 15 and 16.1), the account type, and a reason code. If no matching rule is found, the system proceeds to the Guidance Engine in Step 13.

> **Requirement**: `Price Rule Table Layout.xlsx`, Sheet1:
> - "Revised Price Rules Layout" defines the full column set including Organization, Segment, Market, Cluster, PRCA/Bill To/Ship To, Account Type, Sales Grouping, Product Family/Category/Vendor Family/Like Item Group/Item, Contract Type, GPO Number, Manufacturer Contract ID
> - Levels: "FSS (5), OV (10), COB (15), VM (25), REP (30)"
> - "PE will read in Customer Priority (ascending), Item Priority (ascending), Contract Priority (ascending) order"
> - "PE will read in Sales Grouping descending order — this will ensure that 'Sales Group' specific rules are picked up prior to 'Sales Group' global rules"
> - "PE will read in Contract Type descending order — this will ensure that 'Contract Type' specific rules are picked up prior to 'Contract Type' global rules"
> - "Determine price using the first price rule found"
> - "If no price rule is found, call guidance engine and determine price using retrieved default (target) margin"
> - Default values: "Apply Load To Price: FSS(5) default N, OV(10) default N, COB/VM default Y, REP(30) default Y"
> - Default values: "Use Cost at ST/BT: FSS(5) default N, OV(10) default N"

---

## STEP 11: Retrieve Price Limits (Floor and Ceiling)

**Migration Approach: Redesigned — dedicated limits table with governance controls, sharing the same dimension columns as the price rule table**

The system retrieves the applicable floor and ceiling price limits for this pricing inquiry. In the current JDE system, floors and ceilings were embedded within the price rule hierarchy using specific rule levels (e.g., levels 6, 7, 23 UPTO, 24 UPTO, 25 UPTO). In the microservices implementation, limits are stored in a separate dedicated table with their own selection logic, while sharing the same dimension columns as the price rule table.

The price limit table (legacy F552138, redesigned) is queried using the same customer, item, and contract dimension fields as the price rule selection in Step 10. The system retrieves the lowest-priority matching floor (limit level 50) and the lowest-priority matching ceiling (limit level 60) independently — a floor and a ceiling are separate records, each found via its own priority-based selection.

The selection uses the same priority ordering as price rules: Customer Priority ascending, Sales Grouping descending (specific before global), Item Priority ascending, Contract Type descending (exact match before "ALL"), Contract Priority ascending. The query also filters by **FSS Type** (determined at the Bill To using the 86820 category code from Step 3.5): for FSS-eligible customers, the system matches limit records whose FSS Type corresponds to the customer's FSS classification (VA, GSA, or ECAT); for non-FSS customers, only limit records with a blank FSS Type are eligible. This prevents FSS-specific limits (such as VA/GSA/ECAT floors) from being applied to non-FSS customers, and prevents non-FSS limits from being applied to FSS customers.

The first matching floor record and the first matching ceiling record are each returned independently. If no floor is found, there is no floor constraint. If no ceiling is found, there is no ceiling constraint.

Each limit record includes several fields that control how it is applied:

- **Govern Price Rules**: this determines which price rule levels the limit binds. If set to COB (15), the floor or ceiling governs all price rules at COB and above, as well as guidance pricing. If set to REP (30), the limit governs only REP rules and guidance — COB and VM rules are not bound by the limit. This is a key modernization change that gives the business explicit control over which pricing scenarios are constrained by limits.

- **Apply Load to Limit** (Y/N): this controls which pricing cost is used when computing the limit's dollar amount. If Y (the default), the system uses the same pricing cost that was used for the price rule — meaning the limit computation includes load adjustments. If N, the system uses the cost without load — this is used for current JDE scenarios like the 6, 7, 23/24/25 UPTO replacements where the floor or ceiling must be computed from the unloaded cost.

- **Rule Type**: the formula used to compute the limit's dollar amount — the same rule types as price rules (M for Margin, C for Cost Plus, F for Fixed amount, L for Discount of List for government accounts, U for FSS Default).

- **Percent or Amount**: the percentage or fixed dollar amount used in the formula.

- **Contract Type filtering**: if the Cost Engine returned a GPO, LOC, or MKT contract, the limit's contract type must match that type or be set to "ALL". If the Cost Engine returned a non-contracted result, the limit's contract type must be "NON-CONT" or "ALL". This ensures that contracted and non-contracted transactions can have different floor and ceiling values.

The floor and ceiling dollar amounts are not stored directly — they are computed from the rule type, percent/amount, and the applicable pricing cost when the limit is enforced in Step 22. The limit records provide the formula inputs; the enforcement step computes the actual dollar values.

> **Requirement**: `Price Limit Table Layout.xlsx`, Sheet1:
> - "Limits table will have most of the columns in the price rule with the exception of: levels — the floor and ceilings will not be defined by level but will rather have a column that will identify which levels will be governed"
> - "if the column says COB 15 — then the floor/ceiling will govern all price rules and guidance"
> - "if the column says REP 30 — then the floor/ceiling will govern all REP price rules and guidance (i.e. COB and VM rules that apply will not be bound by the limit)"
> - Apply Load to Limit: "use rule flag (default) — use the same pricing cost you used for rule (Y)" vs "do not apply load — pricing cost must not have load in it in order to compute the floor/ceiling (N)"
> - "User will be required to enter: a customer attribute and an item attribute, OR a customer attribute and a contract attribute, OR all three"
> - "User that can set government FSS pricing should be allowed to create VA/GSA/ECAT Floors. The FSS ceilings should be administered via the new Default FSS Pricing UI"
> Also referenced in `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "reads price limits based on contract selection and customer/cust attr and item/item attr for the specified price date and retrieve the lowest level floor and ceiling"
> - "If no price limit is found, there is no floor and/or ceiling"

---

## STEP 12: Retrieve UOM Diff

**Migration Approach: New capability in the microservices implementation — replaces the current JDE Rx Low UOM feature with a flexible factor-based approach**

The UOM Differentiation feature is a new capability that replaces the current JDE Rx Low UOM pricing logic. In the current JDE system, certain Rx items had a fixed low-UOM pricing override. In the microservices implementation, this is replaced by a flexible factor-based approach where any item can have a UOM-specific pricing factor applied, and customer enrollment controls which customers receive this pricing.

The retrieval is a two-step process:

**Step 1 — Customer enrollment check**: The system first checks whether the customer is enrolled for UOM Differential pricing by querying the UOM Diff Inclusion table. This query matches on the customer's cluster or PRCA number, optionally combined with the item number, and filters by the pricing date falling within the record's effective and termination date range with the disable date blank. If no matching inclusion record is found, UOM Diff does not apply to this transaction and the factor defaults to 1.0 (no adjustment). By default, all customers are excluded from UOM Diff — they must be explicitly enrolled through this inclusion table.

**Step 2 — UOM factor retrieval**: If the customer is enrolled, the system queries the UOM Factor table for the specific item and unit of measure combination. This table stores a factor per item per UOM — for example, item 399 might have a factor of 1.17 for the EA (each) unit of measure and a factor of 1.06 for the BX (box) unit of measure. The factor is retrieved for the pricing date, filtered by effective and termination dates with disable date blank. If no factor is found for the item and UOM combination, an error is raised because the customer was enrolled but no factor data exists for the requested item.

The retrieved UOM Diff factor is not applied at this step — it is stored and applied later in Step 20, after the sell price has been computed. The application of UOM Diff is also conditional on the price rule level: it only applies to price rules above COB (15), meaning it is skipped entirely for FSS (5), OV (10), and COB (15) price rules.

The system uses three tables in total for UOM Differentiation, though only two are used by the Pricing Engine:

- **UOM Diff Exclusion** (used by Guidance Modeling only, not by the Pricing Engine): defines which items or product categories are excluded from UOM Diff analysis in the guidance modeling process
- **UOM Diff Inclusion** (used by the Pricing Engine): defines which customers (by cluster or PRCA, optionally by item) are enrolled for UOM Differential pricing
- **UOM Factor** (used by the Pricing Engine): stores the actual factor values per item and UOM

> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "UOM Diff" worksheet:
> - "UOM Diff — replacing existing Rx Low"
> - "only applies at VM (25) and above — skip UOM Diff if Price Rule is COB 15"
> - "we want to use COB (15) as minimally as possible"
> - "All accounts need to be 'enrolled' — new inclusion table to be used by the Pricing Engine — ex. govt account will probably not be included. NOTE: there are only a few hundred customer clusters"
> - "PE will check inclusion — if yes, read UOM Factors and apply"
> - "Business decides what to load into the UOM Diff table on AlloyDB (UOM Factors) from what GM presents — which factors and which unit of measure to upload — this will be done from Databricks and requires an API"
> - "Business can also add records to UOM Factors on demand — UI on GCP — writing directly to the AlloyDB table"
> - UOM Diff Inclusion table columns: "Unique Key ID, Customer Cluster, PRCA, Item, Effective Date, Termination Date, Disable Date, Notes, Audit Fields"
> - UOM Factor table columns: "Unique Key ID, Item, UOM, Factor, Effective Date, Termination Date, Disable Date, Notes, Audit Fields"

---

## STEP 13: Decision — Guidance or Price Rule?

**Migration Approach: The trigger logic (when to call guidance) is identical to the current JDE system; the guidance engine internals are described in Step 14**

At this point in the flow, the system decides whether to use a price rule or the Guidance Engine to determine the sell price. This decision is the primary branching point in the pricing pipeline.

If no price rule was found in Step 10 (no matching record existed for any level), the system calls the Guidance Engine (Step 14) to retrieve a default target margin, which is then used to compute the sell price. Additionally, if the optional input flag "Get Guidance YN" was set to 'Y' in the original inquiry, the system calls the Guidance Engine regardless of whether a price rule was found — in this case, the guidance output is returned alongside the price rule result for informational purposes.

When the Guidance Engine is called as the primary pricing source (because no price rule was found) and the inquiry originated from an order entry transaction with today's date, the system automatically creates a REP (30) margin rule using the guidance result. This auto-generated rule captures the guidance-derived price so that subsequent pricing inquiries for the same customer and item will find this rule instead of calling guidance again, providing pricing consistency for the customer.

If a price rule was found in Step 10, the system skips the Guidance Engine (unless the "Get Guidance YN" flag was set) and continues directly to the Account Type check in Step 15.

This is a critical flow ordering point: the guidance decision comes FIRST, before the Account Type (20) conditional PCCA retrieval in Step 15. The Account Type check only applies when a price rule WAS found.

> Legacy: Pricing engine flow diagram Stage 6 — guidance check is the first decision point after all retrievals
> **Requirement**: `Price Rule Table Layout.xlsx`, Sheet1:
> - "If no price rule is found, call guidance engine and determine price using retrieved default (target) margin"
> - "always call guidance if Retrieve Guidance Y/N (input) is set to Yes"
> Also referenced in `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "If price rule not found: Get Guidance (GE call)"
> - "If the PE is called from ORD_ENTRY with Today's Date — create a REP 30 M"

---

## STEP 14: Guidance Engine (if triggered)

**Migration Approach: Redesigned — the legacy 10-level cascade with dedicated SQL views and 3-strategy branching is replaced by a simplified 9-level cascade using a flat table with generic customer and item attribute columns. The override mechanism is also redesigned with 9 levels and a "default override" fallback concept. Transaction resolution is obsolete and removed.**

The Guidance Engine provides default margin guidance when no price rule exists for a customer and item combination. It uses a cascading fallback across 9 levels (numbered 10 through 90), progressively broadening the match criteria from most specific (exact PRCA + exact item) to broadest (item only). The cascade stops at the first level that produces a match.

The Guidance Engine is independent of the Cost Engine — it does not require CE results as input. It can be called from the Pricing Engine (when no price rule is found) or independently from the Guidance Dashboard.

### 14.1 Customer Resolution

The system resolves the customer's guidance attributes by querying the PRCA / Customer Cluster table using the PRCA number with the pricing date falling within the effective and termination date range. If the input is a patient or Ship To account, the system first resolves to the associated Bill To and then to the corresponding PRCA before querying the cluster table.

The PRCA record provides: PRCA Number, Organization, Customer Segment, Customer Market, and Customer Cluster. These five attributes are used as the customer dimensions in the cascade levels (Step 14.4).

If no PRCA record is found for the given account and date, the system returns an error — a valid PRCA with customer attributes is required for guidance resolution.

> Legacy: `I5521621_CheckCustomer` (B5521621), queries F5521621
> **Requirement**: Guidance Engine Miro Board, "Guidance Engine - Tables Accessed" section — PRCA / Customer Cluster table schema: PRCA_NUM (PK), ORGANIZATION, CUSTOMER_SEGMENT, CUSTOMER_MARKET, CUSTOMER_CLUSTER, EFFECTIVE_DATE (PK)
> **Requirement**: Guidance Engine Miro Board, "Logic" section — Logic rule 1: "given customer and item information — retrieve necessary attributes from master data" and rule 2: "ensure that patients are handled appropriately — switch to the associated Bill To"

### 14.2 Item Resolution

The system resolves the item's guidance attributes by querying the Item table using the item number. The item record provides: Item Number, Like Item Group, and Product Sub Category. These attributes are used as the item dimensions in the cascade levels (Step 14.4).

If the item is not found, the cascade can still proceed — higher-level cascade entries that use Like Item Group or Product Sub Category (derived from the item classification in Step 3.2) may still produce results. The system does not halt on item-not-found; instead, item-specific levels (10, 30, 50, 70, 90) will naturally fail to match, and the cascade will fall through to levels using Like Item Group or Product Sub Category.

> Legacy: `I5521621_CheckItem` (B5521621), queries F5521622
> **Requirement**: Guidance Engine Miro Board, "Guidance Engine - Tables Accessed" section — Item table schema: ITEM_NUM (PK), LIKE_ITEM_GROUP, PRODUCT_SUB_CATEGORY, EFFECTIVE_DATE (PK), plus item master fields (PRIMARY_UOM, SELL_UOM, BUY_UOM, SALES_GROUP, VENDOR_FAMILY)
> **Requirement**: Guidance Engine Miro Board, "Logic" section — Logic rule 3a: "if the item is new, you will have no main records. If the customer is new, you could still end up with guidance at high customer attribute levels"

### 14.3 Transaction Resolution

**This feature is obsolete and has been removed from the microservices implementation.** The legacy transaction resolution (querying F5521623 for quintile and transaction attributes) is not replicated. The redesigned cascade levels do not use transaction dimensions — they use only customer attributes (PRCA, Cluster, Market, Segment) and item attributes (Item Number, Like Item Group).

> Legacy: `I5521621_CheckTransactionAttributes` (B5521621), queries F5521623 — **not replicated**

### 14.4 Cascade — Guidance Main Selection

The system queries the Guidance Main table to find the lowest-level (most specific) matching record. The table uses two generic columns — `customer_attr` and `item_attr` — whose values correspond to specific customer and item dimensions depending on the level. The system iterates through 9 levels in ascending order, stopping at the first level that produces a match:

| Level | Customer Dimension (customer_attr) | Item Dimension (item_attr) |
|-------|-----------------------------------|---------------------------|
| 10 | PRCA Number | Item Number |
| 20 | PRCA Number | Like Item Group |
| 30 | Customer Cluster | Item Number |
| 40 | Customer Cluster | Like Item Group |
| 50 | Customer Market | Item Number |
| 60 | Customer Market | Like Item Group |
| 70 | Customer Segment | Item Number |
| 80 | Customer Segment | Like Item Group |
| 90 | *(no customer filter)* | Item Number |

For each level, the query matches `customer_attr` against the corresponding customer dimension value and `item_attr` against the corresponding item dimension value, filtered by the pricing date falling within the record's effective and termination date range. Level 90 matches on item only (no customer dimension), making it the broadest fallback — it returns guidance for the item regardless of which customer is requesting it.

All 9 levels are evaluated sequentially for every request. There is no conditional strategy branching based on customer or item resolution results — if the PRCA is not found or the item is not found, the corresponding levels will simply fail to match and the cascade falls through to broader levels.

The Guidance Main table is populated by the Guidance Model (Databricks/PCU), which periodically computes margin targets and stores them at the appropriate specificity levels. The Guidance Engine reads this pre-computed data — it does not compute margins itself.

> Legacy: `McK_GuidanceEngine` (B5521621 lines 381-455), legacy used 10 dedicated views FV5521GA through FV5521GJ with 3 conditional strategies
> **Requirement**: Guidance Engine Miro Board, "Guidance Engine - Retrieve Lowest Level Main Record" section — diagram showing 9 levels (10-90) with CUSTOMER_ATTR and ITEM_ATTR matching, effective date filtering, and "Retrieve Lowest Level Main Record"
> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "PCU - Guidance - GE" worksheet, Row 20: "10+ level of logic to determine 4 margin values... most specific to least specific"

### 14.5 Override Check

After the main cascade completes, the system performs an override check against the Guidance Override table. This check runs unconditionally — regardless of whether the main cascade found a result.

The override table uses 9 levels, each matching on progressively broader customer and item dimensions:

| Level | Customer Dimension | Item Dimension |
|-------|-------------------|---------------|
| 10 | Customer Cluster | Item Number |
| 20 | Customer Market | Item Number |
| 30 | Customer Segment | Item Number |
| 40 | *(no customer filter)* | Item Number |
| 50 | Customer Cluster | Product Sub Category |
| 60 | Customer Market | Product Sub Category |
| 70 | Customer Segment | Product Sub Category |
| 80 | *(no customer filter)* | Product Sub Category |
| 90 | *(default override)* | *(margins only)* |

The system evaluates levels sequentially and returns the first (lowest-level, most specific) matching override. Each level filters by the pricing date falling within the record's effective and termination date range.

**Override replaces main**: If an override record is found, its Base, Target, and Premium margin values replace the corresponding values from the main cascade.

**Default override (Level 90)**: The override table includes a "default" level (90) that returns margins without any customer or item filter. This serves as the ultimate fallback:
- If nothing is found in main AND no specific override matches, the default override provides baseline margins
- If something IS found in main AND the only matching override is the default (Level 90), the system returns the main results — the default override only applies when there is nothing else

> Legacy: `I5521621_GetOverrideGuidance` (B5521621 lines 3589-4302), queries F5521628 — legacy used 7-clause OR with 49 select elements
> **Requirement**: Guidance Engine Miro Board, "Guidance Engine - Retrieve Lowest Level Override Record" section — diagram showing override levels 10-90 with customer/item dimension matching
> **Requirement**: Guidance Engine Miro Board, "Logic" section — Logic rules 3-4: "identify the lowest override level record and if found replace 'main' outputs for GE", "overrides now includes default (last override) — so if nothing is found in main, GE will use last override level", "if something is found in main, and the override is last override — then GE will return main results — i.e. default only kicks in where there is NOTHING else"

### 14.6 Output

The Guidance Engine returns the following values:

- **Base Margin, Target Margin, Premium Margin**: the three margin values from the matched main cascade level or override
- **Base Cost, Target Cost, Premium Cost**: the three cost values corresponding to the margins
- **Base Price, Target Price, Premium Price**: the three price values corresponding to the margins
- **Main Level**: which main cascade level matched (10-90), or null if no main match
- **Override Level**: which override level matched (10-90), or null if no override match
- **Customer attributes**: Organization, Customer Segment, Customer Market, Customer Cluster
- **Item attributes**: Like Item Group, Product Sub Category

The Guidance Engine returns values in primary unit of measure only. Conversion to other UOMs (sell, buy) is performed by the calling application using the UOM conversion factors from Step 3.3.

The Target Margin is the primary value used by the Pricing Engine to compute the guidance-based sell price using the margin formula: SellPrice = PricingCost / (1 - TargetMargin/100).

> Legacy: `McK_GuidanceEngine` (B5521621 lines 331-472)
> **Requirement**: Guidance Engine Miro Board, "Guidance Engine - Tables Accessed" section — Output schema: MAIN_LEVEL, OVERRIDE_LEVEL, BASE_MARGIN, TARGET_MARGIN, PREMIUM_MARGIN, BASE_COST, TARGET_COST, PREMIUM_COST, BASE_PRICE, TARGET_PRICE, PREMIUM_PRICE, CUSTOMER_CLUSTER, CUSTOMER_SEGMENT, CUSTOMER_MARKET, ORGANIZATION, LIKE_ITEM_GROUP, PRODUCT_SUB_CATEGORY, SELECTED_LEVEL
> **Requirement**: Guidance Engine Miro Board, "Logic" section — Logic rule 4: "GE is only returning prices in primary unit of measure (the other values are straight conversion — UOM diff is NOT applied here)"
> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "PCU - Guidance - GE" worksheet, Row 23: "input for PE — displayed to reps"

---

## STEP 15: Account Type (20) Bill To PCCA Pricing Cost Retrieval

**Migration Approach: Redesigned — new conditional logic defined in the pricing engine requirements workbooks**

This step only applies when a price rule was found in Step 10. It handles a specific scenario where the pricing cost needs to be re-retrieved because the price rule targets a different account level than the standard PRCA/PCCA cost retrieved in Step 7.

If the selected price rule's account type is Bill To (20) and the Use Cost at ST/BT flag on the rule is set to 'N', the system checks whether the Bill To's PCCA is different from the PRCA's PCCA. These can differ when a Bill To account is associated with a different PCCA than its PRCA parent — for example, when multiple Bill To accounts roll up to the same PRCA but have different PCCA assignments.

If the PCCAs are different, the system makes an additional Cost Engine call (the same L&O process described in Steps 6-7) to retrieve the Pricing Contract Cost specifically at the Bill To's PCCA. This ensures that the pricing cost used for sell price computation reflects the contracts available to the Bill To's PCCA, not the PRCA's PCCA. The rebate cost from Step 6 is not affected — only the pricing cost basis is updated.

If the PCCAs are the same, or if the price rule's account type is not Bill To (20), or if Use Cost at ST/BT is 'Y' (which means "use the Ship To/Bill To cost directly as the pricing cost basis" — see Step 16.1), this step is skipped and the system continues with the pricing cost already retrieved in Step 7.

> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "If Use Cost as ST/BT is Y, then Set Initial Cost for Pricing = Initial Cost for Rebate"
> - "Else: Compute Pricing Cost (Initial Cost for Pricing + Load PRCA + Customer/GPO Pricing)"
> The Use Cost at ST/BT flag and Account Type column are defined in:
> **Requirement**: `Price Rule Table Layout.xlsx`, Sheet1:
> - "Use cost at ST/BT (instead of PCCA/PRCA)" column with examples:
>   - Account Type 10 (Ship To) with Use Cost at ST = Y: "Ship To Contract Cost from CE"
>   - Account Type 30 (PRCA) with Use Cost at ST = N: "PRCA/PCCA cost"
> - Defaults: "FSS(5) default N, OV(10) default N, COB(15) default N, MF(20) default N"
> In legacy, the PCCA selection was embedded within the price rule evaluation loop. In the microservices implementation, this is a discrete step after rule selection.

---

## STEP 16: Apply Loads & Calculate Pricing Cost

**Migration Approach: Redesigned — combines Cost Engine output with the redesigned Adjustment Engine output and new price rule flags**

This step takes the initial cost values from the Cost Engine calls and the adjustment percentages from the Adjustment Engine, and computes the final Pricing Cost and Rebate Cost that will be used for sell price computation in Step 19.

### 16.1 Select Initial Pricing Cost Basis

The system selects which initial cost value to use as the pricing cost basis, based on the Use Cost at ST/BT flag and the account type from the selected price rule:

If the Use Cost at ST/BT flag on the price rule is 'Y', the system uses the Ship To / Bill To pricing cost from the Cost Engine rebate-side call (Step 6) as the initial pricing cost. This effectively makes the pricing cost basis the same as the rebate cost basis — both sides use the customer's actual contract relationship rather than the PRCA/PCCA pricing account.

If the Use Cost at ST/BT flag is 'N', the system selects the initial pricing cost based on the price rule's account type: for Ship To (account type 10), the Ship To / Bill To pricing cost is used; for Bill To (account type 20), the Bill To's PCCA pricing cost is used (which may have been re-retrieved in Step 15); for PRCA (account type 30), the standard PRCA/PCCA pricing cost from Step 7 is used.

### 16.2 Apply Loads to Pricing Side

If the Apply Load to Price flag on the selected price rule is 'Y', the system applies the vendor-item and admin fee adjustment percentages from Step 8 to the initial pricing cost. The adjustment is computed as a percentage of the initial cost: the vendor-item adjustment value equals the initial pricing cost multiplied by the vendor-item adjustment percentage, and the admin fee adjustment value equals the initial pricing cost multiplied by the admin fee adjustment percentage.

The adjustments are gated by the exclusion flags from Step 8.1. If the transaction is contracted, the system checks the contract vendor-item exclusion flag and the contract admin fee exclusion flag. If either flag is set to 'Y', the corresponding adjustment is suppressed (set to zero) for the pricing side. If the transaction is non-contracted, the non-contract exclusion flags are checked instead. Each of the four exclusion flags operates independently.

If the Apply Load to Price flag is 'N', no load adjustments are applied to the pricing side at all — the pricing cost equals the initial pricing cost with no adjustment.

The final Pricing Cost is: Initial Pricing Cost + Vendor Item Adjustment Value + Admin Fee Adjustment Value.

### 16.3 Apply Loads to Rebate Side

The rebate side always receives load adjustments regardless of the Apply Load to Price flag and regardless of the exclusion flags. The vendor-item and admin fee adjustment percentages are applied to the initial rebate cost from the Cost Engine rebate-side call (Step 6), and the total is added to produce the final Rebate Cost.

The final Rebate Cost is: Initial Rebate Cost + Vendor Item Adjustment Value + Admin Fee Adjustment Value.

> **Note on behavioral change**: In the current JDE system, the rebate cost never included load — load was only applied on the pricing side. The requirements workbook states "Load exclusions apply to pricing cost only — always applied on the rebate side," which means loads ARE applied to the rebate side in the microservices implementation but exclusions do not suppress them. This is a behavioral change from the current JDE system. If this interpretation is incorrect and "always applied on the rebate side" refers to the loads themselves (not the exclusions), this needs clarification from the business.

> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "If Apply Load Flag on Price Rule Table is N: do not compute load dollars"
> - "Else: compute load dollars — load (PRCA/PCCA); customer/GPO Pricing and Customer/GPO Rebate"
> - "If Use Cost as ST/BT is Y, then Set Initial Cost for Pricing = Initial Cost for Rebate; Compute Pricing Cost (Initial Cost for Pricing + Load PRCA + Customer/GPO Rebate)"
> - "Else: Compute Pricing Cost (Initial Cost for Pricing + Load PRCA + Customer/GPO Pricing)"
> **Requirement**: `Load Strategy.xlsx`, "Adjustment Exclusion" sheet:
> - "Load exclusions apply to pricing cost only — always applied on the rebate side (i.e. always reflected in sales compensation cost)"
> **Requirement**: `Price Rule Table Layout.xlsx`, Sheet1:
> - "Apply Load To Price: default to Y for COB/VM, default to N for FSS/OV"
> - "Use Cost at ST/BT: default to N"

---

## STEP 17: FSS Account Check

**Migration Approach: Redesigned — the FSS pricing path is fully isolated from the standard pricing path, simplifying the current JDE interleaved logic**

If the customer was determined to be FSS-eligible in Step 3.5, the pricing engine enters a completely separate pricing path that is isolated from the standard flow. This is a simplification from the current JDE system, where FSS logic was interleaved with non-FSS logic through hard-coded level checks.

For FSS-eligible accounts, the following rules apply:

The system retrieves the Default FSS price from the new FSS default pricing table. This serves as the baseline price for the account. If no Default FSS price exists for the item, the system returns an error — an FSS-eligible account must always have a default price available.

The system reads only FSS (level 5) price rules from the price rule table. All other price rule levels (OV 10, COB 15, VM 25, REP 30) do not apply to FSS accounts and are completely ignored. This prevents non-FSS business rules from ever affecting government pricing.

The system reads only FSS-specific price limits — floor and ceiling records where the FSS Type field is not blank. Non-FSS limits are ignored.

If an FSS price rule is found, the system computes the sell price using the rule's formula (same formulas as Step 19). If the computed price falls below the FSS floor, the floor price is returned instead. If the computed price exceeds the FSS ceiling, the ceiling price is returned instead. If no FSS price rule is found, the Default FSS price is returned as the sell price.

The Guidance Engine (Step 14) is never called for FSS accounts. OV (10) and above, including guidance, are not used for FSS pricing.

After FSS pricing is resolved, the system skips the remaining standard pricing steps (Steps 18 through 24) and proceeds directly to UOM conversion, rounding, and output (Steps 23-25).

> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "If FSS Account:"
> - "Retrieve Default FSS price from new table"
> - "Read Rules — retrieve only FSS 5 rules — others do not apply to FSS"
> - "Read Limits — the FSS Floor and Ceiling will bubble to the top"
> - "READ ONLY FSS LIMITS for FSS Type != Blank"
> - "computed price rule price must be between floor and ceiling"
> - "if computed price is below floor, return floor"
> - "if computed price is above ceiling, return ceiling"
> - "if no price rule found, return Default FSS price"
> - "the above implies that if you do not find Default FSS price — then you have to ERROR"
> - "OV 10 and above including guidance will NOT be used for FSS"

---

## STEP 18: Margin Funding Check

**Migration Approach: Distribution fee computation is identical to the current JDE system; the priority override path logic is defined in the requirements workbooks**

This step evaluates whether the margin funding results from Step 9 should override the pricing determined by the price rule. Margin funding serves two distinct purposes: it always provides a distribution fee (an additional charge passed to the customer), and it optionally provides an override sell price that replaces the price rule result.

**Distribution fee application**: If the margin funding computation in Step 9 returned a non-zero distribution fee, that fee amount is captured as an output of the pricing engine. The distribution fee is always applied regardless of which price rule was selected — it is an additional charge, not a replacement.

**Margin funding price override**: If the margin funding computation returned an override price AND the selected price rule level is above COB (15) — meaning the price comes from a VM (25), REP (30), or guidance-derived rule rather than a contractual obligation — the margin funding override price replaces the current sell price. When this override takes effect:

- The initial cost for pricing is reset to equal the initial cost for rebate (the Ship To/Bill To cost basis from Step 6), ensuring both sides use the same cost foundation
- No load adjustments are applied — the pricing cost equals the initial cost for rebate without any vendor-item or admin fee adjustments
- No UOM Differentiation is applied (Step 20 is effectively skipped for this transaction)
- No floor or ceiling limits are applied (both are treated as zero in Step 22)
- The price rule level is reset to MF (20), and the override price's rule type and percentage are used for the sell price computation in Step 19

This priority logic ensures that margin funding agreements (such as distribution fee arrangements with specific manufacturers like B.Braun or ICU Medical) take precedence over business rules and rep pricing, but do not override contractual obligations (COB 15) which represent binding agreements with GPOs or customers.

If no margin funding override price exists, or if the selected price rule is at COB (15) or below, this step has no effect on the sell price and the system continues with the price rule and pricing cost already determined.

> Legacy: B5521107 lines 2036-2163
> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "If margin funding distribution fee exists and price rule is above COB 15: use margin funding (distribution fee) dollars"
> - "If price rule is above COB 15 and margin funding price exists:"
> - "Set Initial Cost for Pricing = Initial Cost for Rebate"
> - "No loads applied — Pricing Cost will be equal to the Initial Cost for Rebate"
> - "No UOM Diff applied"
> - "replace price with margin funding price"
> - "return MF 20"
> - "No Limits applied — floor and ceiling will both be zero"
> Also referenced in `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Features" sheet:
> - "Margin Funding: Keep — four tables / setup to manage margin funding distribution fee and/or margin funding price"
> - "if margin funding price is found, return MF 20 as the price level"
> - "loads — should they be applied? No"
> - "limits — should they be applied? No"

---

## STEP 19: Compute Sell Price

**Migration Approach: Identical to the current JDE system — all sell price formulas must produce the same results as the current JDE system for each rule type**

The system computes the sell price using the Pricing Cost from Step 16 and the rule type and percentage from the selected price rule (Step 10) or from the margin funding override (Step 18) or from the guidance engine target margin (Step 14). Only one formula is used per pricing inquiry — the formula is determined by the rule type on the selected price rule.

**Rule Type C — Cost Plus**: The sell price is computed by adding a markup percentage to the pricing cost. The formula is:

> Sell Price = Pricing Cost × (1 + Percent / 100)

For example, if the pricing cost is $10.00 and the markup percentage is 25%, the sell price is $10.00 × 1.25 = $12.50.

**Rule Type M — Margin**: The sell price is computed by dividing the pricing cost by the complement of the margin percentage. The formula is:

> Sell Price = Pricing Cost / (1 - Percent / 100)

For example, if the pricing cost is $10.00 and the margin percentage is 25%, the sell price is $10.00 / 0.75 = $13.33. This formula produces a price such that the margin (the difference between sell price and cost, expressed as a percentage of the sell price) equals the specified percentage.

If the margin percentage is exactly 100%, the denominator becomes zero. In this case, the current JDE system returns a sell price of zero rather than raising an error. The microservices implementation must match this behavior — returning zero, not throwing an exception.

If the margin percentage exceeds 100%, the denominator becomes negative and the formula produces a negative sell price. The current JDE system does not guard against this case — it allows negative prices. The microservices implementation should match this behavior.

**Rule Type F — Fixed**: The sell price is set directly to the fixed dollar amount specified on the price rule. No formula computation is needed — the sell price equals the Amount field on the rule, regardless of the pricing cost.

**Rule Type L — Discount of List (Government only)**: The sell price is computed by applying a discount percentage to the government list price (retrieved in Step 3.5). The formula is:

> Sell Price = Government List Price × (1 - Percent / 100)

For example, if the government list price is $100.00 and the discount is 10%, the sell price is $100.00 × 0.90 = $90.00. This rule type is only valid for government accounts (86820 category code) and uses the list price as the base, not the pricing cost.

**Rule Type U — FSS Default Discount**: The sell price is computed by applying a discount percentage to the FSS Default Price (retrieved in Step 17). The formula is the same as rule type L, but uses the FSS Default Price instead of the government list price:

> Sell Price = FSS Default Price × (1 - Percent / 100)

This rule type is only valid for FSS-eligible government accounts.

All intermediate calculations in these formulas use 8 decimal places of precision. The final sell price is rounded to 2 decimal places in Step 24.

> Legacy: `I5521107_CalculateSellPriceUsingCostPlus` (B5521107 line 8927), `I5521107_CalculateSellPriceUsingMargin` (B5521107 line 8949), `I5521107_CalculateDiscountOfList` (B5521107 line 14136)
> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "compute price using price rule (Margin, Cost Plus, Fixed, Discount off FSS, Discount of List)"
> Rule types L and U are also referenced in `Price Rule Table Layout.xlsx`, Sheet1:
> - "U and L can ONLY be used for Govt 86820 accounts"
> - "D/S = 'U' for FSS" (rule type U applies FSS default price discount)
> - "D/S != 'L' for non Gov" (rule type L is restricted to government)

---

## STEP 20: Apply UOM Diff

**Migration Approach: New capability in the microservices implementation — factor-based UOM adjustment with scope and limits interaction rules defined in the requirements**

If the customer was enrolled for UOM Differential pricing and a factor was retrieved in Step 12, the system now applies that factor to adjust the sell price. However, UOM Diff is conditional — it does not apply to all transactions.

**Scope check**: UOM Diff only applies when the selected price rule level is above COB (15). This means it applies to VM (25), REP (30), and guidance-derived prices, but it is skipped entirely for FSS (5), OV (10), and COB (15) price rules. The rationale is that contractual obligation prices (COB and below) represent binding agreements that should not be modified by UOM factors. If the price rule level is COB (15) or below, this step is skipped and the sell price from Step 19 is used unchanged.

**Price adjustment**: When UOM Diff applies, the sell price is multiplied by the UOM factor to produce the revised sell price. For example, if the sell price from Step 19 is $10.16 and the UOM factor for the EA (each) unit of measure is 1.17, the revised sell price is $10.16 x 1.17 = $11.89.

**Limits interaction**: The UOM factor's effect on floor and ceiling limits depends on which price rule levels the limit governs (the Govern Price Rules field from Step 11):

If the limit governs REP (30) and above, meaning the limit only constrains rep rules and guidance pricing, then the UOM factor is applied to the limit values as well as the sell price. Both the floor and the ceiling are multiplied by the same UOM factor. This ensures that the limit and the price are on the same adjusted basis, allowing the UOM Diff to potentially push the price above a non-adjusted limit — which is the intended business behavior for non-contractual pricing.

If the limit governs COB (15) and above, meaning the limit constrains all pricing including contractual obligations, then the UOM factor is applied to the sell price only. The floor and ceiling values remain at their original unadjusted amounts. This prevents UOM Diff from overriding a contractual limit — the adjusted price is still constrained by the original limit.

The UOM Diff amount (the difference between the adjusted sell price and the original sell price) is captured as a separate output field for transparency and auditability.

> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "UOM Diff" worksheet:
> - "only applies at VM (25) and above — skip UOM Diff if Price Rule is COB 15"
> - "we want to use COB (15) as minimally as possible"
> - Scenario table for REP 30: "ceiling x UOM Factor, price x UOM Factor, floor x UOM Factor" (factor applied to all three)
> - Scenario table for COB 15+: "ceiling x 1, price x UOM Factor, floor x 1" (factor applied to price only, limits stay at original)
> - "when PE applies UOM Diff: Floors and Ceilings — if the limit governs only REP (30) and above, we should apply UOM Diff to the Limit computation and thereby allow pricing to break the limit"
> - "COB 15 should be configurable — i.e. a value that the PE retrieves before applying the necessary logic"
> - Output fields: "Revised Price, Revised Floor Price, Revised Ceiling Price, UOM Diff Amount"
> - "option: round and then apply UOM diff factor — otherwise cannot accurately reverse engineer the price before UOM Diff factors was applied"

---

## STEP 21: Apply Margin Base Pricing

**Migration Approach: Basic MBP lookup is in scope for the current phase; the automated high watermark logic is deferred to a future phase per explicit business decision**

Margin Base Pricing (MBP) provides pricing consistency for customers by preventing sudden price changes when contract costs fluctuate. It applies only when the selected price rule is a Margin (M) rule at the REP (30) level — it does not apply to COB, VM, or any other rule type or level.

NS: If Price Rule selected is at Ship To level or Use ST/BT Cost is Y then this is treated as Ship to Pricing
If Ship to Pricing is applied then margin base pricing will not be applied

**Current phase — basic MBP lookup**: The system queries the stored pricing table for historical pricing records matching the customer, item, UOM, and price rule ID. It looks back over a configurable window (default 45 days) for the most recent pricing record. The query splits into two paths based on contract status:

For contracted transactions, the system queries for historical records where a contract (price list ID) was present, sorted by pricing date descending to get the most recent. If the most recent record's pricing cost does not match the current pricing cost (indicating the contract cost has changed), the system re-queries with the pricing cost as an additional filter to find the last time this exact cost was used.

For non-contracted transactions, the system queries for historical records where no contract was present (price list ID is null or blank), also sorted by pricing date descending.

The system returns the historical sell price and pricing cost from the matched record, along with a flag indicating that MBP was applied.

**Future phase — automated high watermark and pricing stability**: The full MBP logic, which the business ultimately wants but has explicitly deferred, includes automated handling of contract transitions:

- When a contract falls out (customer loses contracted pricing), the price goes up because acquisition cost is typically higher than contract cost. The system would track this and use the non-contracted price.
- When the same contract returns at the same cost, the system would return to the previous contracted price rather than computing a new one — providing consistency.
- When a contract returns at a higher cost, the system would compute a new price and pass the cost increase to the customer.
- When a contract returns at a lower cost, the system would keep the higher previous price rather than passing the cost decrease to the customer — protecting McKesson's margin.

This automated logic requires tracking a high watermark of sell prices across contract transitions, which is not being built in the current phase. Instead, the business will manage pricing stability manually by loading fixed-price rules for specific customers.

> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Margin Base Price" worksheet:
> - "BUSINESS DECISION: Pricing Stability can be managed manually in the current phase by having the business load price rules with fixed pricing for specific customers — i.e. solve first for 'margin base pricing' first and push Pricing Stability automation process to a future phase."
> - "Don't want to drop — potential need for future customers to have Pricing Stability"
> - "we would like to remove these two buckets [MBP contracted and non-contracted] so that we are not tracking the high watermark at the price rule level"
> - "the business wants the new solution to ensure that new margin base price logic is smart enough to go back to the right contracted price when a contract falls out and then comes back in"
> - "Pricing Stability (protecting relationships) always trumps MBP (strategy)"
> - "MBP will apply to 'M' rules and if using the same price rule 'level' (other condition), retrieve last sell price from sales order to compare to"
> - "ability to only apply MBP logic for REP 30's (decision here is that there is not equivalents for PRL 29 MBP's in the future)"

---

## STEP 22: Enforce Limits

**Migration Approach: The enforcement formula (floor/ceiling clamping) is identical to the current JDE system; the governance logic that determines which limits apply to which rule levels is a redesigned capability**

After the sell price has been computed (Step 19), optionally adjusted by UOM Diff (Step 20), and optionally adjusted by MBP (Step 21), the system enforces the floor and ceiling limits retrieved in Step 11.

**Governance check**: Before enforcing a limit, the system checks whether the limit applies to the current price rule level. Each limit record has a Govern Price Rules field (from Step 11) that specifies the threshold level:

If the limit's governance level is COB (15), the limit applies to all price rules at COB (15) and above, including VM (25), REP (30), and guidance-derived prices. This is the broadest governance — the floor or ceiling constrains nearly all pricing scenarios.

If the limit's governance level is REP (30), the limit applies only to REP (30) rules and guidance-derived prices. COB (15) and VM (25) rules are NOT constrained by this limit. This allows contractual obligations and business rules to produce prices outside the limit range, while still constraining rep-level pricing and guidance.

If the current price rule level is below the limit's governance level, the limit is not enforced and the sell price passes through unchanged.

**Enforcement**: The floor and ceiling are enforced independently — each is checked separately:

If a floor limit applies and the sell price is below the floor price, the sell price is raised to the floor price. The customer cannot receive a price lower than the floor regardless of what the price rule or guidance computed.

If a ceiling limit applies and the sell price is above the ceiling price, the sell price is lowered to the ceiling price. The customer cannot be charged more than the ceiling regardless of what the price rule or guidance computed.

If both a floor and ceiling apply, both are checked in sequence. A zero value for either floor or ceiling means that limit does not exist and is not enforced.

**Pricing cost for limit computation**: The dollar amount of the floor or ceiling is computed using the same formula types as sell price (M, C, F, L, U from Step 19), but the pricing cost used depends on the Apply Load to Limit flag from Step 11. If the flag is 'Y', the limit is computed using the same pricing cost that was used for the price rule (including loads). If the flag is 'N', the limit is computed using the pricing cost without load adjustments — this is important for current JDE scenarios where floors and ceilings were defined relative to unloaded cost.

> Legacy: `I107_SetPriceToLimit` (B5521107)
> **Requirement**: `Price Limit Table Layout.xlsx`, Sheet1:
> - "if the column says COB 15 — then the floor/ceiling will govern all price rules and guidance"
> - "if the column says REP 30 — then the floor/ceiling will govern all REP price rules and guidance (i.e. COB and VM rules that apply will not be bound by the limit)"
> - Apply Load to Limit: "use rule flag (default) — use the same pricing cost you used for rule (Y)" vs "do not apply load — pricing cost must not have load in it in order to compute the floor/ceiling (N)"
> Also referenced in `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "Compare price (PRL or Guidance) to floor price and ceiling price and override to limit if limits are exceeded"
> - "If no price limit is found, there is no floor and/or ceiling"

---

## STEP 23: UOM Conversion (Output)

**Migration Approach: Identical to the current JDE system**

After the sell price has been finalized through all computation, adjustment, and enforcement steps, the system converts all output values from the primary UOM to the requested UOM specified in the original pricing inquiry.

The conversion applies to all monetary output values: sell price, rebate amount, distribution fee, pricing cost, rebate cost, acquisition cost, compensation cost, floor price, and ceiling price. The conversion uses the UOM conversion factors retrieved in Step 3.3 (sell-to-primary, primary-to-sell, buy-to-primary, primary-to-buy).

The system produces output values in all three UOMs: primary, sell, and buy. For the sell UOM output, the primary-to-sell conversion factor is applied. For the buy UOM output, the primary-to-buy conversion factor is applied. The primary UOM values are the raw computed values without conversion.

This conversion step occurs before rounding (Step 24), ensuring that rounding is applied to the final converted values rather than to intermediate primary-UOM values that are then converted (which could compound rounding errors).

> Legacy: `I107_UOMConversion` calls `GetItemUoMConversionFactor` (B4000520)

---

## STEP 24: Rounding

**Migration Approach: Identical to the current JDE system**

The system rounds all monetary output values to 2/4 decimal places or no rounding depending upon the values received in szInvokingProgramID as below. This is the final computation step — no further modifications are made to the values after rounding.

- **szInvokingProgramId(AA10)**:
- **NO_ROUND** — Returns all price/Cost/margin values without rounding
- **ROUND_FOUR** — Returns all price/Cost/margin values in FOUR decimal places
- **ORD_ENTRY or Blank** — Returns all price/Cost/margin values in TWO decimal places

Rounding occurs after all computations are complete, including sell price computation (Step 19), UOM Diff application (Step 20), MBP adjustment (Step 21), limit enforcement (Step 22), and UOM conversion (Step 23). Intermediate calculations throughout the pipeline use 8 decimal places of precision to minimize accumulated rounding errors, but the final output values are rounded to 2 decimal places to match the precision expected by downstream systems (order entry, invoicing, etc.).

The rounding mode follows the current JDE behavior — standard mathematical rounding (round half up).

> Legacy: `I107_RoundValues` (B5521107) uses `nRoundTo = 2` with `MathRound` for all output fields

---

## STEP 25: Build Output

**Migration Approach: Optimized from the current JDE system — the same output fields are returned, with potential additions for new new microservices features (UOM Diff, new cluster identifiers, etc.)**

The system maps all computed values to the final output response. The output contains the complete pricing result for the inquiry, including all intermediate values needed for transparency, auditability, and downstream consumption by order entry, pricing inquiry screens, and sales compensation systems.

**Price outputs** (returned in all three UOMs — primary, sell, and buy):
- Sell Price — the final price after all computations, adjustments, and limit enforcement
- Price Rule ID, Level, Type, Percent, and Amount — identifies which rule produced the price and the formula inputs used
- Allow Price Override flag and Reason Code — from the selected price rule

**Cost outputs**:
- Pricing Cost — the cost basis used for sell price computation (from Step 16)
- Rebate Cost — the rebate-side cost (from Step 16)
- Acquisition Cost — the raw item acquisition cost (from Step 5)
- Rebate Amount — the rebate derived from the rebate cost
- Distribution Fee — the margin funding distribution fee (from Step 9)
- Compensation Cost — the cost used for sales representative compensation

**Limit outputs**:
- Floor Price and Ceiling Price — the enforced limit values (from Step 22)

**Contract and GPO outputs**:
- Rebate Contract ID, Tier, and Type — from the Cost Engine rebate-side call (Step 6)
- Pricing Contract ID, Tier, and Type — from the Cost Engine pricing-side call (Step 7)
- GPO Numbers and CAPS GPO cross-reference numbers — for reporting and downstream system integration

**Guidance outputs** (if the Guidance Engine was called in Step 14):
- Floor Margin, Target Margin, Premium Margin, Default Margin
- Selected Level and Level ID
- Customer, Item, and Transaction Cluster identifiers
- Override Type and Override Unique ID

**UOM Diff outputs** (if UOM Diff was applied in Step 20):
- UOM Diff Factor — the factor that was applied
- UOM Diff Amount — the dollar difference between the adjusted and original sell price
- Pre-UOM-Diff sell price — the sell price before UOM Diff was applied (for reverse engineering)

**Load/Adjustment outputs**:
- Vendor Item and Admin Fee adjustment percentages and dollar values for both pricing and rebate sides
- Load record identifiers for traceability

**Error and status outputs**:
- Error Code and Error Message — if any step encountered an error or warning
- Processing flags and diagnostic information

> Legacy: `I107_PE_ExtedendOutputMapping` (B5521107 lines 3464-3753)
> **Requirement**: `Pricing Strategy - Price Rule - Limits - PE - CE - Discussion.xlsx`, "Pricing Engine Logic" sheet:
> - "build output columns — including converting to appropriate UOM (input), returning values in all three UOMs"

---

## APPENDIX: Item Master Table — Columns in AlloyDB

| Tables | Columns | Description | Notes |
|--------|---------|-------------|-------|
| F4101 | IMITM | Short Item Number | PK |
| | | Effective Date | PK |
| F4101 | IMLITM | 2nd Item Number | |
| F4101 | IMDSC1 | Description Line 1 | |
| F4101 | IMDSC2 | Description Line 2 | |
| F4101 | IMUOM1 | Unit of Measure - Primary | |
| F4101 | IMUOM2 | Unit of Measure - Secondary | |
| F4101 | IMUOM3 | Unit of Measure - Purchasing | |
| F4101 | IMUOM4 | Unit of Measure - Pricing | |
| F4101 | IMCARP | Vendor Family Number | |
| F4101 | IMSTKT | Stocking Type | |
| F4101 | IMPRP0 | Sales Group | |
| F4101 | IMTFLA | Temporary Item Flash Message | |
| F4101 | IMSRP6 | Legend Code | |
| F4101 | IMPRP3 | Drop Ship Type | |
| F4101 | IMSRP5 | Product Type | |
| F4101 | IMURRF | Vendor Abbreviation | |
| F5541TAG | ITAA10 | Product Sub Category Code | join with F5541TAG.ITITM = F4101.IMITM |
| F5541TAG | ITA115 | Speciality RX Item Flag | |
| F5541FAM | FMY55PFAM | Product Family | join with F5541FAM.FMY55SBCD = F5541TAG.ITAA10 |
| F5541FAM | FMY55PCAT | Product Category Code | |
| F5541FAM | FMY55PGCD | Product Group Code | |
| Item Group Table (Guidance Model) | | Like_Item_Group | join with ITM_NUM = F4101.IMITM |
