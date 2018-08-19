## Rationale
Certain types like the _[Bitmap](https://msdn.microsoft.com/en-us/library/windows/desktop/ms534420%28v=vs.85%29.aspx)_ class are "greedy" in a sense that they process all the presented data at once, even if the consumer only wanted a part of it. _Bitmap_ parses the whole file before returning, and it doesn't care that you wanted only a part of it. This model doesn't help you read parts of bitmap, but it conceptualizes an idea of objects that aren't fully loaded, but may be queried for more data.

This concept was formed with two requirements in mind: to be easy to use and easy to implement. At the consumer side, accepting a completable object and retrieving its properties has to be as easy as if it were a normal object. At the producer side, implementing the completable interface should require minimal effort for the programmer, and almost no modifications to the parsing algorithm. If you already have a code that parses e.g. a file, it should be straightforward to convert the code to the completable pattern.

## The _ICompletable_ interface
The _[ICompletable](https://github.com/IllidanS4/SharpUtils/blob/master/ObjectModel/ICompletable.cs)_ interface is the basis of this API. It represents an object whose state may be incomplete, and completed via the consumer's interactions. Completable properties of types that implement this interface shall be read-only, and defined using the _[Partial](https://github.com/IllidanS4/SharpUtils/blob/master/ObjectModel/Partial.cs)_ class. The generic _Partial_ class represents a part of a completable object, which may or might not have been completed yet.

The standard mechanism is to take the _Value_ of the properties, and the implementation of the _Partial_ class (which actually inherits from _[Lazy](https://msdn.microsoft.com/en-us/library/dd642331(v=vs.110).aspx?f=255&MSPPError=-2147217396)_) ensures that the property is fully loaded when you want to retrieve its value. The _ICompletable_ interface also contains other mechanisms for values of its properties. _RegisterReceiver_ registers an action for a property that is invoked when the value of the specified property is available. _WaitForProperty_ is called internally when the value of a _Partial_ property is requested, but it may be called directly.

"Waiting" for a property should invoke the code necessary to construct the value of the specified property. There is no actual waiting happening, or any other thread operation (this concept is intended for single-thread classes). If the property isn't assigned a value during the completion of the object, _[PropertyIncompleteException](https://github.com/IllidanS4/SharpUtils/blob/master/ObjectModel/PropertyIncompleteException.cs)_ is thrown.

Assuming we have an object _o_ with properties _A_ and _B_, obtaining their value is straightforward:

	Console.WriteLine(o.A.Value);
	Console.WriteLine(o.B.Value);

As you can see from the example, the consumer doesn't have to use any methods from the _ICompletable_ interface. The implementation ensures that no extra properties are constructed, and also that no code is run twice.

Please note that the actual algorithm that produces the properties is usually sequential. For an image, it means that usually the header comes before the bitmap data, so if you wait for the image size, the pixels will not be loaded. However, it is up to the actual class which properties come first.

## Creating completable types
If you have a sequential algorithm, the _[Completable](https://github.com/IllidanS4/SharpUtils/blob/master/ObjectModel/Completable.cs)_ class should be inherited from to make the implementation easier. It ensures that all methods are implemented correctly, and wraps the code that produces the properties into the completable pattern.

The constructor of a completable class should only store (and validate) its parameters and the rest of the code should be contained in the _Completion_ method. The best way to implement the method is by using iterator blocks.

Assigning values to properties is done by yielding special "property assignment messages" which are constructed via the _Property.Set_ method. Due to the usage of _Lazy_ as the base type for the properties, the produced value is first added to a list, and retrieved when the value of the property is first needed.

The producer needs to initialize the properties in a special way, override the _ContainsProperty_ method, and provide the implementation for the _Completion_ method. The example type for the aforementioned type can be implemented like this:

	public class CompletableTest : Completable
	{
		public Partial<int> A{get; private set;}
		public Partial<int> B{get; private set;}
		
		public CompletableTest()
		{
			A = new Partial<int>(this);
			B = new Partial<int>(this);
			
			A.MarkCreated();
			B.MarkCreated();
		}
		
		public override bool ContainsProperty<T>(Partial<T> property)
		{
			if(Object.ReferenceEquals(property, A)) return true;
			if(Object.ReferenceEquals(property, B)) return true;
			else return false;
		}
		
		protected override IEnumerable<Property> Completion()
		{
			yield return Property.Set(A, 10);
			Thread.Sleep(1000);
			yield return Property.Set(B, 100);
		}
	}

If the consumer waits for property _A_, the value is returned immediately. If the consumer waits for property _B_, both properties are are initialized.

_MarkCreated_ must be called exactly once in the constructor for all properties of the class. Other option is to use the constructor of _Partial_ with the `out Partial<T> property` parameter. The reason for this quirk is that the _Partial_ class registers its own receiver, but this requires the object to already know that the property belongs to the instance (from _ContainsProperty_), so the properties must be assigned before that method is run. If you use `readonly` fields to represent the properties, the alternative constructor can be called.

Because of the comparison of generic types, _Object.ReferenceEquals_ must be used instead of `==` in the _ContainsProperty_ method (the compiler probably thinks that the comparison will be never successful and doesn't realize that it can be so if the generic argument matched the type of the property). 