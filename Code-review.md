# Code review notes

The notes here list some minor issues with the code that are typically easy to fix or do not need to be fixed at all (take it as suggestions, rather). These are not a high-priority problems.

- [ ] It seems that *suffixing* the test classes witht the word `Test` is a more often used convention (e.g. use `TestJavascriptLoader` instead of `TestJavascriptLoader`)
- [ ] It is not necessary to prefix all the test methods with `test`: write more what the test does (e.g. `shallGetNullForNonExistingFile` instead of `testGetFileContentNotExist`)
- [ ] In `TestAbstractSiteHandler#testGetMethodFromQuery1` you can shorten the code by using `Assert.assertEquals(Arrays.asList("int", "int"), mi.getParams());`
- [ ] Repeated code in `TestAbstractSiteHandler` shall be factored out to a separate method.
- [ ] Do the methods `getMethodFromQuery` and `chainParameters` really belong to `AbstractSiteHandler`? They ought to be static, at least.
- [ ] `TestDetailedSiteHandler`: create your own assert or factor out the repeated code into a method.
- [ ] `TestDetailedSiteHandler`: split the code into more tests (helps to pin-point the actual origin of the potential failure better)
- [ ] `ResultDatabaseCache`: add constructor to specify the URL
- [ ] `ResultDatabaseCache`: drop the special methods for testing, find a way how to use the normal ones (otherwise you are testing your *testing* code, not your *production* one)
- [ ] `TestMeasurementResult`, `TestMethodInfo`: use `Assert.assertNotEquals()` and `Assert.assertEquals`
- [ ] `TestMethodInfo`: is it necessary to use actual package/class names? Using shorter names would make the code more readable. Probably also using constants for the `Workload` & co. classes...
- [ ] `TestMethodMeasurer`: use the standard `Assert.assertArrayEquals` method instead of the home-brewed one
- [ ] `MethodMeasurer#findOtherValues` ought to be static
- [ ] `TestMethodMeasurer#testFindOtherValuesSimple` could be simplified to `Assert.assertArrayEquals(new double[] {14, 16, 18}, MethodMeasurer.findOtherValues(2, 12, 20, 3)`...
- [ ] `TestMethodMeasurer`: use constant for the epsilon
- [ ] `TestMethodMeasurer`: split the code into more tests (e.g. in `testReturnHowManyInInterval` or `testFindNearestPossibleValue`)
- [ ] `Statistics` class shall be decoupled from the measured method. Create a `MeasurementStatistic` class that will bound together the method, workload, arguments and the numbers together.
- [ ] `@ParamDesc`: use `value` for the attribute name. You do not need to specify its name when using it.
- [ ] `example002.Generators`: factor out common code
- [ ] `example002.SimpleWaiting`: the enums can have methods that would tell number of milliseconds to wait. That would remove the awful `switch`.
- [ ] `GralTest`: what shall the code measure? If only the plot rendering, that the data must be generated outside of the plotting routine.
- [ ] `AnnotationParser`: factor out common code
- [ ] `AnnotationParser`: handling of default values is not very consistent. Probably making two versions: provide extra parameter with default or throw an exception would make all the methods behave similarly.
- [ ] `AnnotationWorker`: what does the *worker* means here?
- [ ] `AnnotationWorker`: invert the `if`s. If the annotation is not of the correct type, `continue` the loop.
- [ ] `AnnotationWorker`: save the package name in a named constant, maybe?
- [ ] `doclets` package: list somewhere which classes are yours, which you modified and which you left intact
- [ ] `sentSuccesHeaderAndBodyAndClose()` ought to be in some `HttpExchangeUtils` class rather than in the abstract handler
- [ ] `ClassSiteHandler#returnHeading()` uses hard-coded `localhost:8080`.
- [ ] `ClassSiteHandler#formatMethods()` can accept `Collection` instead of `ArrayList`
- [ ] `ResultCacheForWeb` can return `Collection` instead of `ArrayList` (or at least `List` if you expect random-access)
- [ ] Make the *Sorry, there was a problem* string a constant somewhere.
- [ ] The site handlers can assume that there is a database connection. The caller shall take care of displaying an error message.
- [ ] `MethodMeasurer` class shall do only one thing. Move the unit conversions etc. to separate classes. They ought to be static, by the way.
- [ ] Rethink how the interface to the cache and for measuring looks like. Below is just a sketch of something that could maybe simplify the code a little bit and be more extensible than the current solution. Notice that there is also a special interface for measuring. That would allow to change different measuring backends (e.g. using reflection vs. generated code). The code is also probably more ready if we would like to measure other stuff than just execution time (e.g. also measure consumed memory or cache misses). The code below misses a place where the "quality" of the measurement is handled. That is partly done by the runner but it ought to be reflected in the result as it tells the framework whether more measurements are needed.
```java
/* Bind together all the information describing single point.
 * That is, method, workload and parameters (probably together
 * with version of the method/workload?).
 */
interface BenchmarkSetting {  getMethod(), getWorkload(), .... }

/* Bind together benchmark settings and the resulting statistics.
 * The statistic loading can be lazy if the results are stored in
 * multiple tables.
 */
interface BenchmarkResult {
   BenchmarkSetting get...();
   Statistic getStatistic();
}

/* Get and store results in the database. */
interface ResultDatabase {
   void connect() throws ...;
   BenchmarkResult getResult(BenchmarkSetting s) throws NotConnected, NoSuchData, ...;
   ...
}

/* Runs the measurement. Mutual exclusion is responsibility of the caller. */
interface BenchmarkRunner {
   Statistic measure(BenchmarkSetting s);
}
```
