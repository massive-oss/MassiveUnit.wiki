### Naming your test classes

Test classes should always end with 'Test.hx' 

	ExampleTest.hx

This ensures that the munit build tool ignores other classes (such as Mock objects) when generating the TestSuite.

### Test

	@Test
	public function testExample():Void
	{
		Assert.isTrue(true);
	}

### Async Test

	import massive.munit.util.Timer;
	
	...
	
	@Test("Async")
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
	
		@Test("Async")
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

1. Compile your test runner with the testDebug compiler flag
	-D testDebug

If you add testDebug as a compiler flag to your test runner build then Munit will only run tests that have the @TestDebug metadata. This is an easy way to run a single test during development.

1. Set the @TestDebug flag on a test

	@Test
	@TestDebug
	public function testExample():Void
	{
		Assert.isTrue(true);
	}

2. Compile TestMain with the testDebug flag

	-main TestMain
	-D testDebug
	...

Note: As of 0.9.1.1 this replaces the use of the default haxe -debug compiler flag
