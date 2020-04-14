
# The Tezos balance_updates Table

## Purpose

The `balance_updates` table records each change in balance on every account. These balance updates are categorized and indexed such that it becomes easy to identify balance changes due to transactions, endorsement & baking rewards, unfrozen deposits, etc. 

## Overview of data

| Source           | Kind     | Category | Note                                                                   |
|------------------|----------|----------|------------------------------------------------------------------------|
| operation        | freezer  | deposits | Frozen endorsement and seed nonce revelation deposit for bakers        |
| operation        | freezer  | rewards  | Frozen endorsement and seed nonce revelation reward for bakers         |
| operation        | freezer  | fees     | Frozen operation fees awarded to bakers                                |
| operation        | contract | -null-   | Fees deducted from operation sender or endorser funds moved to freezer |
| operation_result | contract | -null-   | Sent or received amounts between accounts                              |
| block            | freezer  | deposits | Frozen deposits for bakers                                             |
| block            | freezer  | rewards  | Frozen rewards for bakers                                              |
| block            | freezer  | fees     | Frozen fees for bakers                                                 |
| block            | contract | -null-   | Bakers account deductions for deposits                                 |

## Key Columns

### Source

Balance updates can originate from blocks (baking rewards, frozen & unfrozen deposits), operations (operation fees) and operation results (balance transfers between accounts):

```sql
select distinct source from tezos.balance_updates;
-- operation
-- operation_result
-- block
```

### Kind

Balance updates can effect either regulars contracts or the freezer which stores all frozen tez on the behalf of bakers:

```sql
select distinct kind from tezos.balance_updates;
-- freezer
-- contract
```

### Category

Balance updates are either related to baking and endorsements (deposits, rewards & fees) or just transfers between accounts (null). 

```sql
select distinct category from tezos.balance_updates;
-- deposits
-- rewards
-- fees
-- -null-
```