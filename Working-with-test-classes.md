### Naming your test classes

Test classes should always end with 'Test.hx' 

	ExampleTest.hx

This ensures that the munit build tool only picks up test classes when generating the TestSuite.

### Test

	@Test
	public function testExample():Void
	{
		Assert.isTrue(true);
	}

### Async Test

	import massive.munit.util.Timer;
	
	...
	
	@AsyncTest
	public function testAsyncExample(asyncFactory:AsyncFactory):Void
	{
		var handler:Dynamic = asyncFactory.createHandler(this, onTestAsyncExampleComplete, 300);
		timer = Timer.delay(handler, 200);
	}

	private function onTestAsyncExampleComplete():Void
	{
		Assert.isFalse(false);
	}


### Setup and teardown

	@BeforeClass
	public function beforeClass():Void
	{
	}

	@AfterClass
	public function afterClass():Void
	{
	}

	@Before
	public function setup():Void
	{
	}

	@After
	public function tearDown():Void
	{
	}

### Ignoring a Test

	@Ignore("Runs too slow, needs optimised") @Test
	public function testExample():Void
	{
		Assert.isTrue(true);
	}

Sometimes you want to temporarily disable a test. Methods annotated with `@Test` that are also annotated with `@Ignore` will not be executed as tests. `@Ignore` takes an optional explanation of why the test was disabled. This can be useful for reporting and when returning to these later.

The default `PrintClient` will log ignored tests with a comma (`,`) and include the number of ignored tests in the final statistics. If you wish to see a more complete list of tests that have been ignored, pass "true" to the `PrintClient` constructor (you'll find this in your `TestMain.hx`) and the results will then include a list of ignored tests along with any explanation provided in the `@Ignore` annotation.


### Full Example

	package;

	import massive.munit.util.Timer;
	import massive.munit.Assert;
	import massive.munit.async.AsyncFactory;

	/**
	* Auto generated ExampleTest for MassiveUnit. 
	* This is an example test class can be used as a template for writing normal and async tests 
	* Refer to munit command line tool for more information (haxelib run munit)
	*/
	class ExampleTest 
	{
		private var timer:Timer;
	
		public function new() 
		{
		
		}
	
		@BeforeClass
		public function beforeClass():Void
		{
		}
	
		@AfterClass
		public function afterClass():Void
		{
		}
	
		@Before
		public function setup():Void
		{
		}
	
		@After
		public function tearDown():Void
		{
		}
	
	
		@Test
		public function testExample():Void
		{
			Assert.isTrue(true);
		}
	
		@AsyncTest
		public function testAsyncExample(asyncFactory:AsyncFactory):Void
		{
			var handler:Dynamic = asyncFactory.createHandler(this, onTestAsyncExampleComplete, 300);
			timer = Timer.delay(handler, 200);
		}
	
		private function onTestAsyncExampleComplete():Void
		{
			Assert.isFalse(false);
		}

	}



### Testing a single method

If you add testDebug as a compiler flag to your test runner build then Munit will only run tests that have the @TestDebug metadata. This is an easy way to run a single test during development.

First, Set the @TestDebug flag on a test

	@Test
	@TestDebug
	public function testExample():Void
	{
		Assert.isTrue(true);
	}

Second, Compile TestMain with the testDebug flag

	-main TestMain
	-D testDebug
	...


Note: As of 0.9.1.1 this replaces the use of the default haxe -debug compiler flag
