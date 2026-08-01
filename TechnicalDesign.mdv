# Technical Design

# Parent-Child Pricing Automation

## 1. Overview

This solution automates the synchronization of Sales Trade Agreements and Retail Discount records between Parent Items and Child Items in Microsoft Dynamics 365 Finance & Operations.

The objective is to ensure that whenever pricing or discounts are maintained for a Parent Item, all associated Child Items automatically inherit the same pricing information without manual intervention.

The implementation is designed using Microsoft recommended extension patterns, batch processing, and X++ business logic.

---

# 2. Solution Architecture

```
                +----------------------+
                | Released Product     |
                +----------------------+
                           |
                           |
                  Parent Item Mapping
                           |
                           |
              +--------------------------+
              | Parent Item Validation   |
              +--------------------------+
                           |
                           |
                Nightly Batch Execution
                           |
             +-------------+--------------+
             |                            |
             |                            |
   Sales Trade Agreement          Retail Discount
      Synchronization             Synchronization
             |                            |
             +-------------+--------------+
                           |
                           |
                  Sales Order Pricing
```

---

# 3. Functional Components

The solution consists of the following technical components.

## 3.1 Released Product Extension

The Released Product table is extended by introducing a new field.

Field Name

Parent Item

Purpose

Stores the Item Number of the Parent Product.

Business Rules

• Parent Item cannot reference itself.

• Parent Item must exist.

• Multiple Child Items may reference the same Parent.

---

## 3.2 Form Extension

Released Products form is extended.

New control

Parent Item

Lookup

Released Products

Validation

Only valid released products are allowed.

The lookup is implemented using standard D365 lookup framework.

---

# 4. Batch Processing

Two independent batch processes are designed.

## Batch 1

Sales Trade Agreement Synchronization

Responsibilities

• Find Parent Items

• Retrieve active Trade Agreements

• Find Child Items

• Copy Trade Agreement Lines

• Create Journal

• Post Journal

• Log execution

Execution

Scheduled Batch

Frequency

Nightly

---

## Batch 2

Retail Discount Synchronization

Responsibilities

• Read Parent Discount Lines

• Identify Child Items

• Create Child Discount Lines

• Copy Discount Values

• Lock Child Records

Execution

Scheduled Batch

Frequency

Nightly

---

# 5. Processing Flow

Step 1

User creates Child Item.

↓

Step 2

User selects Parent Item.

↓

Step 3

Batch Job starts.

↓

Step 4

Batch retrieves Parent Trade Agreements.

↓

Step 5

Batch retrieves Parent Discounts.

↓

Step 6

Child Agreements are generated.

↓

Step 7

Child Discount Lines are generated.

↓

Step 8

Transaction Logs are stored.

---

# 6. Data Flow

Released Product

↓

Parent Item

↓

Trade Agreement

↓

Batch Logic

↓

Child Agreement

↓

Sales Order

↓

Price Calculation

---

# 7. Validation Design

The following validations are implemented.

Validation 1

Parent Item must exist.

Validation 2

Parent Item cannot equal Child Item.

Validation 3

Duplicate Trade Agreement should not be created.

Validation 4

Only active Trade Agreements are copied.

Validation 5

Expired Agreements are ignored.

Validation 6

Child Pricing cannot be edited manually.

Validation 7

Child Discount Lines are system managed.

Validation 8

Parent cannot be deleted if Child Items exist.

---

# 8. Trade Agreement Synchronization

The synchronization process follows these steps.

Read Parent Item

↓

Read Active Agreements

↓

Compare Existing Child Agreements

↓

If Agreement already exists

Skip

Else

Create Agreement

↓

Insert Journal Line

↓

Post Journal

↓

Complete

This approach prevents duplicate records while ensuring Child Items remain synchronized.

---

# 9. Retail Discount Synchronization

The Retail Discount synchronization follows similar logic.

Read Parent Discount

↓

Find Child Items

↓

Create Discount Line

↓

Copy Values

↓

Apply Lock

↓

Save

---

# 10. Error Handling

The following scenarios are handled.

• Parent Item not found

• No Child Items

• Duplicate Agreement

• Invalid Item

• Posting Failure

• Batch Failure

• Database Exception

Each exception is logged for troubleshooting.

---

# 11. Logging

Each batch execution stores execution details.

Log Information

• Execution Date

• Start Time

• End Time

• Parent Item

• Child Item Count

• Agreements Created

• Discounts Created

• Errors

• Status

This information helps support teams monitor batch execution.

---

# 12. Performance Considerations

The solution is optimized to reduce processing time.

Techniques

• Process only active Parent Items

• Process unique Parent Items

• Skip expired records

• Avoid duplicate inserts

• Minimize database round trips

• Use efficient queries

---

# 13. Security

Only authorized users can

• Assign Parent Item

• Execute Batch

• View Logs

Child pricing records are maintained only by system processes.

---

# 14. Extensibility

The design follows Microsoft's extension model.

Extension Points

• Table Extension

• Form Extension

• Event Handlers

• Batch Framework

• Service Classes

No overlayering is required.


# 17. Conclusion

The solution provides an automated mechanism for maintaining Parent and Child pricing consistency while reducing manual effort, minimizing pricing errors, and improving operational efficiency.

The design follows D365 Finance & Operations extensibility guidelines and supports future enhancements without impacting standard application functionality.
