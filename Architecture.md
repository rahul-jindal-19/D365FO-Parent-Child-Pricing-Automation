                                    ┌─────────────────────────────┐
                                    │     User / Product Manager  │
                                    │─────────────────────────────│
                                    │ Create Child Item           │
                                    │ Select Parent Item          │
                                    │ Maintain Products           │
                                    └──────────────┬──────────────┘
                                                   │
                                                   │
                                                   ▼
                 ┌──────────────────────────────────────────────────────────┐
                 │            Released Product (InventTable)                │
                 │──────────────────────────────────────────────────────────│
                 │ Item Id                                                  │
                 │ Item Name                                                │
                 │ Parent Item (Custom Field)                               │
                 │ Validation                                                │
                 └──────────────┬───────────────────────────────────────────┘
                                │
                                │ Parent-Child Mapping
                                ▼
             ┌──────────────────────────────────────────────┐
             │          Validation & Business Rules         │
             │──────────────────────────────────────────────│
             │ ✓ Parent Exists                             │
             │ ✓ Parent ≠ Child                            │
             │ ✓ Prevent Duplicate Mapping                 │
             │ ✓ Child Cannot Be Parent of Itself          │
             │ ✓ Parent Cannot Be Deleted                  │
             └──────────────┬───────────────────────────────┘
                            │
                            │
                            ▼
         ┌───────────────────────────────────────────────────────┐
         │            Parent-Child Pricing Engine                │
         │───────────────────────────────────────────────────────│
         │ Reads Parent Item                                     │
         │ Finds Child Items                                     │
         │ Applies Business Rules                               │
         │ Calls Batch Processing                               │
         └──────────────┬────────────────────────────────────────┘
                        │
      ┌─────────────────┴──────────────────┐
      │                                    │
      ▼                                    ▼
┌─────────────────────┐           ┌────────────────────────┐
│ Sales Price Batch   │           │ Retail Discount Batch  │
│─────────────────────│           │────────────────────────│
│ Read Trade Agreement│           │ Read Discount Lines    │
│ Copy Parent Price   │           │ Copy Parent Discount   │
│ Create Journal      │           │ Create Child Lines     │
│ Post Journal        │           │ Lock Child Lines       │
└──────────┬──────────┘           └───────────┬────────────┘
           │                                  │
           ▼                                  ▼
┌──────────────────────┐          ┌────────────────────────┐
│ Trade Agreement      │          │ Retail Discount Tables │
│──────────────────────│          │────────────────────────│
│ Child Price Created  │          │ Child Discount Created │
│ Duplicate Checked    │          │ Parent Sync Maintained │
└──────────┬───────────┘          └──────────┬─────────────┘
           │                                 │
           └───────────────┬─────────────────┘
                           │
                           ▼
          ┌─────────────────────────────────────────────┐
          │        Sales Order / Retail Transaction     │
          │─────────────────────────────────────────────│
          │ User selects Child Item                     │
          │ System reads Child Price                    │
          │ System applies Child Discount               │
          │ Customer receives Parent Pricing            │
          └─────────────────────────────────────────────┘
