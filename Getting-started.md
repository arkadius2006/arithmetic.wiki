# Using library

## Handling large integers

    NaturalArithmetic arithmetic = // get instance
    BinaryOperator<Natural> multiplication = arithmetic.multiplication();

    Natural factorial = arithmetic.one();
    for (int i = 2; i < 1000; i++) {
        factorial = multiplication.apply(factorial, arithmetic.ofInt(i))
    }
    System.out.println(factorial);

## Handling rational numbers with zero-precision

    RatioArithmetic arithmetic = // get instance
    BinaryOperation<Ratio> addition = arithmetic.addition();
    BinaryOperation<Ratio> division = arithmetic.division();

    Ratio r1 = division.apply(arithmetic.ofInt(1), arithmetic.ofInt(3));
    Ratio r2 = division.apply(arithmetic.ofInt(2), arithmetic.ofInt(3));
    Ratio r3 = addition.apply(r1, r2);

    Assert.assertEquals(arithmetic.ofInt(1), r3);
    System.out.println(r3); // will output 1. No things like 0.9999999
