# ASSIGNMENT LAB 1

## Question1 

# This is question 1 code with description:

## Requesting transactions:

`print('Enter your type of transaction (deposit or withdrawal) followed by the amount of money: ')`

`amount = 0`

## Allowing to input as any transactions as needed until stopped (until no transaction is entered):

`while True:`
    `transaction = input()`

## Stating when the input will terminate:
  `  if transaction == "":`

        `break`

## Stating how long the input will continue:
   ` else:`

##  Spliting the type of transaction and the amount (0 for type of transaction, 1 for amount):
`        transaction = transaction.split(" ")`

## Indicating that deposits will be added to the amount:
        `if transaction[0] == "Deposit":`

            `amount = amount + int(transaction[1])`

## Indicating that withdrawals will be substracted from the amount:
  `      elif transaction[0] == "Withdrawal":`

            `amount = amount - int(transaction[1])`

## Priting the final balance:
`print('Your remaining account balance after the transactions as above is: ' + str(amount))`