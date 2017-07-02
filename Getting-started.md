# Using library

## Handling large integers

    NaturalArithmetic arithmetic = // get instance
    BinaryOperator<Natural> multiplication = arithmetic.multiplication();

    Natural factorial = arithmetic.one();
    for (int i = 2; i < 1000; i++) {
        factorial = multiplication.apply(factorial, arithmetic.ofInt(i))
    }
    System.out.println(factorial);

