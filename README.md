# S1000D Model Identifier

S1000D Model Identifier (MI/MOI) List from the NATO Support and Procurement Agency ([NSPA](https://www.nspa.nato.int/about/life-cycle-management/supply-automation/S2000M)).

Issue of November 20, 2026 

The list currently contains several duplicate model identifiers. Although some of the entries have already been flagged, we have identified additional duplicate or incorrect entries. The following model identifiers, among others, are affected:
 
- 09 / 9
- CLASS219SS
- COMBAIRSYSK130
- DZ
- ZU

Use `jq '.Codes[] | select (.MOICode == "09")' s1000d-mi-codes.json` to see duplicates.

[jq](https://jqlang.org) is a lightweight and flexible command-line JSON processor.