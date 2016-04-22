Welcome to the Sugarola wiki!

## Objectives ##

• Learn the language of FPS

## Instructions ##

1. Do exercises 2.2, 2.3, 2.4, and 2.5 on pages 34,35 of the textbook with the
extensions and modifications noted below for 2.5.

2. Give an FSP specification for each exercise. Make sure that the LTSA
tool can reproduce the traces specified in each problem, if applicable.

3. For problem 2.5, change the specification to reflect the drink machine in
the TLC: This machine only accepts American coins (5 cents, 10 cents,
and 25 cents) and a can of Sugarola costs 85 cents.

4. Write a Java Application which implements Problem 2.5: the Sugarola machine.

At a minimum, your program should have a class called DrinkMachine.
DrinkMachine will have three methods: getActions, performAction,
and performActions. Action is an enumerated constant of
actions that your drink machine should perform.

• ArrayList<Action> getActions(): Returns the list of available actions
that are capable of being performed in the current DrinkMachine
state.

• boolean performAction(Action action): If possible, performs the specified
action and returns true. If not possible, returns false.

• boolean performActions(ArrayList<Action< trace): Given a trace of
actions, performs each of them sequentially. If any action cannot be
performed, this method returns false. Otherwise, true.

5. Unit test DrinkMachine. Consider the following trace of someone depositing 4 quarters to a drink machine. This should return true.

deposit.25 -> deposit.25 -> deposit.25 -> deposit.25
-> dispense -> return.10 -> return.5

This trace of actions should return false. The machine accepted money
before returning change back to the customer.

deposit.25 -> deposit.25 -> deposit.25 -> deposit.25
-> dispense -> deposit.25

Create 5 additional traces in your unit testing.