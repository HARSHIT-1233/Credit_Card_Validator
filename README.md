
# Credit Card Validation Script (Luhn's Algorithm)

This Python script implements the Luhn Algorithm to validate a given credit card number. The algorithm is commonly used to verify the validity of credit card numbers by performing a checksum calculation. The script will check if the credit card number is potentially valid based on this checksum.

How It Works:

Input: The user is prompted to enter a credit card number, which can be in the form of a sequence of digits, optionally separated by spaces or dashes.

Formatting: The script cleans the input by removing any dashes or spaces, ensuring that only the numeric characters are considered.

Reversing the number: The digits are reversed to simplify the calculation process.

Checksum Calculation:

Odd-indexed digits are added directly to a sum.

Even-indexed digits are doubled. If doubling results in a value greater than or equal to 10, the sum of the digits of that result is added to the total.

Validation: The total sum is then checked. If the sum is divisible by 10, the credit card number is considered valid; otherwise, it is considered invalid.


## Requirements
- Python 3.x

## How to Use
1. Clone or download the repository.
2. Run the script in your terminal or Python environment.
3. Enter a credit card number when prompted to validate its authenticity.
