# Test 123
Welcome to the Test wiki!  
___Noe her___

    public static void AssertInRange(Func<double> argument, double min, double max)
    {
        if (argument() >= min && argument() <= max)
            return;
        string name = ResolveParameterName(argument);
        throw new ArgumentOutOfRangeException(name, argument(), string.Format("Must be in the range {0}-{1}", min, max));
    }
