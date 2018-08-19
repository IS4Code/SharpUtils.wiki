## Introduction
I got the idea to create this API after reading Eric Lippert's article on [iterators](https://blogs.msdn.microsoft.com/ericlippert/2009/07/23/iterator-blocks-part-five-push-vs-pull/), and Jon Skeet's [implementation](https://blogs.msmvps.com/jonskeet/2008/01/04/quot-push-quot-linq-revisited-next-attempt-at-an-explanation/) of LINQ on these types, so I thought I could create my own, in part as a form of practice, but also to generalize certain methods and concepts in WinApi.

I am aware of [Reactive Extensions](https://msdn.microsoft.com/en-us/library/hh242985(v=vs.103).aspx), but I have no experience with it and I have taken no inspiration from it.

## Rationale
To obtain elements from a collection, there are two "objects" (may not be actual .NET objects) that communicate the elements over - the producer and the consumer.

In the "pull" approach (standard _[IEnumerable](https://msdn.microsoft.com/en-us/library/system.collections.ienumerable(v=vs.110).aspx)_), the producer is the _[IEnumerator](https://msdn.microsoft.com/en-us/library/system.collections.ienumerator(v=vs.110).aspx)_ which can be queried for more elements, and tell if there are any more elements. Another example of such a producer is the _[ArgIterator](https://msdn.microsoft.com/en-us/library/system.argiterator(v=vs.110).aspx)_ value type. The consumer is the actual piece of code that queries the enumerator for more elements. The producer is passive, because it produces no elements on its own, they must be actively "pulled" from it. In unmanaged code, this model is used mainly in COM interop.

The "push" model is the opposite. Here, the producing object or code creates the elements sequentially on its own, "pushes" them to the consumer object (delegate), and optionally, the consumer object may return whether no more elements are expected, effectively terminating the iteration. This type of iterator is not represented much in .NET for reasons I will explain later, but the _[IObservable](https://msdn.microsoft.com/en-us/library/dd990377(v=vs.110).aspx)_ interface is a generalisation of this concept. The _[ForEach](https://msdn.microsoft.com/en-us/library/bwabdf9z(v=vs.110).aspx)_ method is a partial realisation of this technique, but lacks many features. In WinApi, functions like _[EnumWindows](https://msdn.microsoft.com/en-us/library/windows/desktop/ms633497(v=vs.85).aspx)_ are an example too.

Both models are equally valid and usable, but each shares its own set of issues. Usually, the "pull" model is easier to use for the consumer, because it only needs to call a method to get the next element, but it is not as simple for the producer to create a new class, define its state, and return specific elements based on it. Before the introduction of iterator blocks in C#, it was not trivial to implement enumerable objects, but with `foreach` on one side and `yield` on the other, it is fairly easy to use this model for both sides.

The "push" model is really simple for the producer, needs no syntactic sugar or state machines, and only requires a single function to consume the elements. However, the consumer almost always needs to pass a state together with the function, and if the framework or the producer doesn't support this, ugly tricks must be performed to iterate the collection (fortunately, .NET delegates contain both a function and its state, and lambdas are an easy way to create them). The downsides of this model that cannot be so easily overcome are the general inability to control the flow of elements, pause it or resume it and store it for later (although this is beyond the scope of simple `foreach`).

## Basic types
Reactive collection in this library are represented with the _[IIterable](https://github.com/IllidanS4/SharpUtils/blob/master/Collections/Reactive/IIterable.cs)_ interface with a single method, _Iterate_. The method takes an _[IIterator](https://github.com/IllidanS4/SharpUtils/blob/master/Collections/Reactive/IIterator.cs)_ interface and calls its appropriate methods during the iteration. _OnNext_ is called when a new element is produced, and _OnCompleted_ is called when the collection is at its end (analogous to `yield return` and `yield break`). The _OnNext_ method returns a bool signaling whether it should be given more elements, or the iteration should be stopped. That's all.

The _[EnumIterable](https://github.com/IllidanS4/SharpUtils/blob/master/Collections/Reactive/EnumIterable.cs)_ class can be used as an example of the usage:

	public class EnumIterable<T> : IIterable<T>
	{
		readonly IEnumerable<T> collection;
		
		public EnumIterable(IEnumerable<T> collection)
		{
			this.collection = collection;
		}
		
		public void Iterate(IIterator<T> iterator)
		{
			foreach(T value in collection)
			{
				if(!iterator.OnNext(value)) break;
			}
			iterator.OnCompleted();
		}
	}

This class turns a standard collection in the "pull" model to the "push" model. It pushes all elements in the collection to the iterator, and marks the end with _OnCompleted_. Notice that generally, the iterable collection shoudn't be modified by calling _Iterate_, which should keep its state to itself (like it's with _IEnumerator_).

The opposite conversion, i.e. "push" to "pull" is non-trivial, because it needs interrupting the _Iterate_ method to execute code outside of it. That is also a big reason for using the "pull" model by default, because the opposite conversion is much harder. The solution in this project, _[IterEnumerable](https://github.com/IllidanS4/SharpUtils/blob/master/Collections/Reactive/IterEnumerable.cs)_, is using fibers (either implemented by threads, or supported by WinApi).

## Links and LINQ
Now that we have the necessary basis for iterable collections (from now on, "iterable" will refer to "push"-based collections, while "enumerable" will refer to "pull"-based collection), there is still no way to modify, filter, or otherly process the elements in a generic way. Such a class must be both _IIterable_, because we need to iterate it, of course, but also _IIterator_ in a way, because it must be used by its underlying iterable collection.

I have split this class into two concepts. The first is _[IIteratorLink](https://github.com/IllidanS4/SharpUtils/blob/master/Collections/Reactive/IIteratorLink.cs)_ which is something that can be provided with elements, but can be also passively observed by other iterators. _Subscribe_ adds a "listener" to the object which will be given all elements that are pushed to the iterator. However, we also need a way to actually combine the link with an iterable to produce a new iterable collection.

	private class LinkIterable<TSource, TResult> : IIterable<TResult>
	{
		readonly IIterable<TSource> iterable;
		readonly IIteratorLink<TSource, TResult> link;
		
		public LinkIterable(IIterable<TSource> iterable, IIteratorLink<TSource, TResult> link)
		{
			this.iterable = iterable;
			this.link = link;
		}
		
		public void Iterate(IIterator<TResult> iterator)
		{
			using(var handle = link.Subscribe(iterator))
			{
				iterable.Iterate(link);
			}
		}
	}

The consumer's iterator is passed to the link for the duration of the iteration, and the link is responsible with passing the elements to the provided iterator.

Now I had two options, either provide the minimum implementation of _IIteratorLink_ and modify the code of _LinkIterable_ for different LINQ functions, or make a powerful system of links that can be used to create any LINQ function. I chose the latter. _[BasicIteratorLink](https://github.com/IllidanS4/SharpUtils/blob/master/Collections/Reactive/BasicIteratorLink.cs)_ contains all the necessary implementation and methods to allow deriving new LINQ iterators in a simple way:

	public abstract class BasicIteratorLink<TSource, TIntermediate, TResult> : IIteratorLink<TSource, TResult>
	{ /* lots of code */ }
	
	private class SelectIterator<TSource, TIntermediate, TResult> : BasicIteratorLink<TSource, TIntermediate, TResult>
	{
		readonly Func<TIntermediate, TResult> selector;
		
		public SelectIterator(IIteratorLink<TSource, TIntermediate> source, Func<TIntermediate, TResult> selector) : base(source)
		{
			this.selector = selector;
		}
		
		protected override bool OnNextInternal(TIntermediate value)
		{
			return OnNextFinal(selector(value));
		}
	}

Notice there are _three_ generic parameters now. _TSource_ is what the source (or producer) iterator link expects to obtain from an iterable collection, _TIntermediate_ is the type of elements the iterator link should produce (could be the same as _TSource_), and _TResult_ is the final type of the transformed elements (produced by this iterator link). This allows for easy chaining of iterator links without having to produce a new iterable collection each time. And because an iterator link can be attached with any observer iterator, getting side values is easy too.

The methods provided by _BasicIteratorLink_ are _OnNext_ (provided wtih an element from the source collection), _OnNextInternal_ (receiving the element processed by the inner link), and _OnNextFinal_, whose task is to push the element to all subscribed iterators. The respective _Completed_ versions of these methods are also provided. Usually, it is necessary to override only the _Internal_ one.
