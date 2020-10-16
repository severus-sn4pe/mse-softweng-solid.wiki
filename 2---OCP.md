# Open Closed Principle (OCP)

> A module should be open for extension but closed for modification.

Meaning: We should write our modules so that they can be extended, without requiring them to be modified. **Abstraction is key to the OCP**. By conforming to the OCP, we create modules that are extensible, without being changed. That means, we can add new features to existing code, without changing existing code and by only adding new code. 

## Example
Let's assume we want to display products (Books) on a website. Each product should be displayed with some details. The provided details depend on the type of product, for example, a paper book will display its physical size (LxW) whereas an e-book will display its download size.
### The Problem
In the following code snipped, we have a `ProductDetailsPrinter` class which will print the details to the website based on the concrete product.

Suppose we extend our software to have more than 2 possible product types, we have to update the If else statement in `PrintDetailsOf()`, thus we are required to touch existing code.

```java
public class ProductDetailsPrinter {
	public void PrintDetailsOf(IProduct product) {
		if(product instanceof PaperBook) {
			PaperBook paperBook = (PaperBook)product;
			System.out.println(paperBook.name + " " 
			+ "by " + paperBook.author + ". "
			+ "Ships as paper book with size (LxW) " + paperBook.sizeInMm.height + "x" + paperBook.sizeInMm.width);
		}else if(product instanceof EBook) {
			EBook eBook = (EBook)product;
			System.out.println(eBook.name + " " 
			+ "by " + eBook.author + ". "
			+ "Download size: " + eBook.fileSizeInMB + "MB.");
		}else {
			throw new IllegalArgumentException("Unknown product " + product.getClass().getName());
		}
	}
}
```


### The Solution
The following snippet shows a better version of the `ProductDetailsPrinter` from above. By defining a method `GetDetails()` in the IProduct interface we force each concret product to create the details string by itself.

If we want to add another product type, we can simply create another class which implements the interface `IProduct` (-> open for extension).  The existing code requires no changes and keeps working as before (-> closed for manipulation).

```java
public interface IProduct {
	public String GetDetails();
}

public class ProductDetailsPrinter {
	public void PrintDetailsOf(IProduct product) {
		System.out.println(product.GetDetails());
	}
}

public class EBook implements IProduct {
	public String name;
	public String author;
	public double fileSizeInMB;
	
	@Override
	public String GetDetails() {
		return name + " " 
		+ "by " + author + ". "
		+ "Download size: " + fileSizeInMB + "MB.";
	}
}

public class PaperBook implements IProduct {
	public String name;
	public String author;
	public Rectangle sizeInMm;
	
	@Override
	public String GetDetails() {
		return name + " " 
		+ "by " + author + ". "
		+ "Ships as paper book with size (LxW) " + sizeInMm.height + "x" + sizeInMm.width;
	}
}

// let's add another customer type:
public class EReader implements IProduct {
	public String name;
	public double storageCapacityInGB;
	
	@Override
	public String GetDetails() {
		return name + " " 
		+ "with " + storageCapacityInGB + "GB storage capacity";
	}
}
```

The OCP cannot always be fully achieved, but even partial OCP compliance can make dramatic improvements in the structure of an application. It is always better if changes do not propagate into existing code that already works. **If you don't have to change working code, you are less likely to break it. **