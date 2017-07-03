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

## Rounding

    RatioArithmetic arithmetic = // get instance
    BinaryOperator<Ratio> power = arithmetic.power();
    Ratio tickSize = power.apply(10, -2); // 0.01

    Ratio price1 = Ratio.ofDecimalString("58.4623");
    Ratio price2 = Ratio.ofDecimalString("58.5116");

    BinaryOperator<Ratio> floor = arithmetic.floor();
    Ratio r1 = floor.apply(price1, tickSize); // 58.46
    Ratio r2 = floor.apply(price2, tickSize); // 58.51

    BinaryOperator<Ratio> subtraction = arithmetic.subtraction();
    Ratio movement = subtraction.apply(r2, r1); // 0.05

    BinaryOperator<Ratio> quotient = arithmetic.quotient();
    Ratio ticks = floor.quotient(movement, tickSize); // 5

In this example we use approach round down to nearest tick, then compute number of tick between. Sometimes we want  to compute number of ticks between right away:

    BinaryOperator<Ratio> subtraction = arithmetic.subtraction();
    BinaryOperator<Ratio> floor = arithmetic.floor();
    BinaryOperator<Ratio> ceil = arithmetic.ceil();

    Ratio difference = subtraction.apply(price2, price1); // 0.0493
    Ratio floorTicks = floor.apply(difference, tickSize); // 4
    Ratio ceilTicks = ceil.apply(difference, tickSize); // 5

## Advanced: computing real values
    Real pi = // get formula
    Series<Ratio> series = pi.newSeries();
    for (int i = 0; i < 1000: i++) {
        Iteration<Ratio> iteration = series.nextIteration();
        Ratio value = iteration.getValue();
        System.out.println("Pi approximation: " + value);
    }