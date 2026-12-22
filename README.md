# northstar-production-dispatch-system
Console-based Python app for a factory to manage orders, raw-material stock, production batches, quality checks and dispatch. Auto-calculates rejection % (≤5% accepted, else quality hold), dispatches accepted goods only, and generates a daily report. Uses functions, *args, **kwargs, loops and input validation.

Features
Add and view customer orders (customer, product, quantity, due date)
Check raw-material availability before production and show any shortage
Create production batches (planned and produced quantity) and reduce material stock
Quality inspection with automatic rejection percentage
5% or less: ACCEPTED
Above 5%: QUALITY HOLD
Dispatch only accepted, undispatched goods, up to the available quantity
Daily production report calculated from the entered data
Input validation, so invalid entries never crash the program
Requirements
Python 3.x (no extra libraries needed)
How to run
python northstar.py

The menu keeps running until you choose option 8 (Exit). The program starts with 3 sample orders and 3 sample batches already loaded.

Menu options
Option	Action
1	Add a customer order
2	View all orders
3	Check raw-material availability
4	Create a production batch
5	Enter quality inspection result
6	Dispatch finished goods
7	View daily production report
8	Exit
Products and materials
Product	Raw material	Material per unit	Opening stock
Coupling A	Steel Rod	0.5 kg	500 kg
Bracket B	Steel Sheet	0.3 kg	300 kg
Housing C	Aluminium	0.8 kg	400 kg
Business rules
Order quantity must be a positive whole number. Customer and product names cannot be blank.
Required material = planned quantity × material per unit.
If material is short, production does not start and the shortage is displayed.
Produced quantity cannot exceed planned quantity. Rejected quantity cannot exceed produced quantity.
Rejection % = rejected ÷ produced × 100.
Dispatch quantity must be above zero, within the available accepted stock and within the order's pending quantity.
Raw-material stock reduces after production. Finished-goods balance reduces after dispatch.

Design choice: raw material is deducted for the planned quantity when the batch is created, because the material is issued to the shop floor for the whole plan.

Sample report
==================================================
NORTHSTAR COMPONENTS - DAILY PRODUCTION REPORT
==================================================
Total orders received      : 4
Total planned production   : 500 units
Total produced             : 488 units
Total rejected             : 22 units
Accepted production        : 286 units
Batches on quality hold    : 1
Dispatch completed         : 50 units
Finished goods available   : 236 units
Pending dispatch           : 500 units
--------------------------------------------------
RAW MATERIAL STOCK
  Steel Rod: 400.0 kg
  Steel Sheet: 240.0 kg
  Aluminium: 320.0 kg
==================================================
Python concepts used
Data types: str, int, float, bool; lists and dictionaries
Operators: arithmetic, comparison, assignment, logical
if / elif / else, for loops and a while loop for the main menu
Functions for every menu operation
*args in add_all() and show_daily_report()
**kwargs in add_order()
Testing

The program was tested with 20 cases, including:

order quantity of 0, a negative number and text
blank customer name and unknown product
material shortage
produced more than planned, and rejected more than produced
exactly 5% rejection (accepted) and 6% rejection (quality hold)
dispatch beyond available stock, and from a quality-hold batch
invalid menu options

See TEST_RECORD.md for the full test table.

Project files
File	Purpose
northstar.py	Complete application
README.md	Project documentation
TEST_RECORD.md	Test cases and results
Note

This is a training project built with practice data. The figures are not real company records.
