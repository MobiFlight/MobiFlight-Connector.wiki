### RPN TIPS AND TRICKS
This page is intended to contain an unsorted list of snippets of RPN code to solve different little problems.

1. **Changing the units on a variable to suit the K: event.**
   The K event for setting the Xpndr or Squawk code is (>K:XPNDR_SET) and it expects to receive this code in units "BCO16".  How do you convert a four digit decimal code to BCO16?  Easy.  Have MSFS do the conversion for you by using an Lvar as intermediate storage, 

   Say you want to set the code to 7000,

   `7000 (>L:My Xpndr Code, number) (L:My Xpndr Code, BCO16) (>K:XPNDR_SET)` 

   Here, we just store the decimal value in a user defined Lvar and immediately recall its value with a different unit (BCO16) and feed that to the K: event.

2. 