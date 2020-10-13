# Single Responsibility Principle (SRP)

> A class should have only one reason to change.

Meaning: A class should only have one responsibility and all functions and properties of it should conform with this responsibility. If this is true there will only be one reason to change this class.

## Example

### The Problem

Having one class `Invoice` that handles the invoice calculation but also printing and writing the invoice leads to many issues. For example if we want to introduce the option to save the invoice into a database we need to update the `Invoice` class. If we want to add a GUI we need to update the `Invoice` class. Sooner or later this class will grow exponentially and the purpose of the class gets fuzzy.

```java
public class Invoice {
    public Invoice() {
        // set properties
    }

    public double calculateTotal() {
        // calculate the total price
    }

    public void printInvoice() {
        // Prints the invoice to STDOUT
    }
    
    public void saveToFile(String filename) {
	// Creates a file with given name and writes the invoice
    }
}
```

### The Solution

The best solution for this problem is to create multiple classes. One for the invoice handling itself, one for printing the invoice and one for storing the invoice to a file. This way if we want to introduce another persistence method we can just create a new class that only handles this new method.

It also simplifies the dependencies. The printer class can be in the UI layer and does not need to be in the business or data layer. With that we only need to know how to render or maybe translate values in the UI layer.

```java
public class Invoice {
    public Invoice() {
        // set properties
    }

    public double calculateTotal() {
        // calculate the total price
    }
}

public class InvoicePrinter {
    private Invoice invoice;

    public InvoicePrinter(Invoice invoice) {
        this.invoice = invoice;
    }

    public void printInvoice() {
        // Prints the invoice to STDOUT
    }
}

public class InvoiceFilePersistence {
    private Invoice invoice;

    public InvoiceFilePersistence(Invoice invoice) {
        this.invoice = invoice;
    }
    
    public void saveToFile(String filename) {
	// Creates a file with given name and writes the invoice
    }
}
```