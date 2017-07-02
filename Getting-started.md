# Using library
Please have a look at some examples of using the library.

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

## Finding best ratio approximations

    Ratio arithmetic = // get instance
    Ratio pi = arithmetics.ofDecimalString("3.14159265358979323846264338327950288419716939937510");

    Ratio r1 = arithmetic.approximate(pi, 100);
    System.out.println(r1); // will print 22/7. This is the best ratio approximation for pi among all fractions with denominator <= 100

    Ratio r2 = arithmetic.approximate(pi, 150);
    System.out.println(r2); // will print 333/106

    Ratio r3 = arithmetic.approximate(pi, 1000);
    System.out.println(r3); // will print 355/133

    Ratio r4 = arithmetic.approximate(pi, 20000);
    System.out.println(); // will print 52163/16604

By the way, to store the last ratio we need only 4 bytes + object overhead, compared to 100 bytes of initial PI string.