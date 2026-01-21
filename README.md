# Collection list & LINQ join Example

A C# console application demonstrating LINQ query operations with product data management. This project showcases joining multiple data collections and displaying related product information.

## 📋 Description

This project implements a simple product management system using LINQ (Language Integrated Query) to demonstrate data querying and joining operations across three related entities: Products, Product Categories, and Product Models.

## 🚀 Features

- **LINQ Join Operations**: Demonstrates multi-table joins using LINQ query syntax
- **Product Data Management**: Handles product information including pricing, specifications, and categorization
- **Anonymous Type Projections**: Uses anonymous types to create custom result sets
- **Console Output**: Displays joined product data in a formatted console view

## 🛠️ Technologies

- **.NET Framework 4.8**
- **C# 7.0+**
- **LINQ (Language Integrated Query)**

## 📁 Project Structure

```
Ex_01_LINQ_Evi/
│
├── Product.cs              # Product entity model
├── ProductCategory.cs      # Product category entity model
├── ProductModel.cs         # Product model entity model
├── Program.cs              # Main program with LINQ queries
├── App.config              # Application configuration
└── Product Sample.txt      # Sample data reference
```

## 🏗️ Entity Models

### Product
- ProductID
- Name
- ProductNumber
- Color
- StandardCost
- ListPrice
- Size
- Weight
- ProductCategoryID (Foreign Key)
- ProductModelID (Foreign Key)

### ProductCategory
- ProductCategoryID
- Name

### ProductModel
- ProductModelID
- Name

## 💻 Usage

The main program performs a three-way join operation:

```csharp
var result = (from c in category
              join p in product on c.ProductCategoryID equals p.ProductCategoryID
              join m in model on p.ProductModelID equals m.ProductModelID
              select new { p.Name, p.ListPrice, p.StandardCost, Category = c.Name, model = m.Name }
            ).ToList();
```

This query:
1. Joins Product with ProductCategory on ProductCategoryID
2. Joins the result with ProductModel on ProductModelID
3. Projects selected fields into an anonymous type
4. Displays product name, category, and model information

## 🎯 Sample Data

The project includes sample data for:
- **56 Products** (Road bikes, mountain bikes, and frames)
- **41 Product Categories** (Bikes, Components, Clothing, Accessories, etc.)
- **19 Product Models** (Various frame and clothing models)

## 🔧 Requirements

- Visual Studio 2017 or later
- .NET Framework 4.8 Runtime

## 📦 Installation

1. Clone the repository:
```bash
https://github.com/SKahasun/Collection-list-LINQ-join-Example
```

2. Open the solution in Visual Studio:
```bash
cd Ex_01_LINQ_Evi
start Ex_01_LINQ_Evi.sln
```

3. Build and run the project (F5)

## 🖥️ Running the Application

1. Build the solution in Visual Studio
2. Run the console application
3. View the output showing product names with their categories and models
4. Press any key to exit

## 📊 Example Output

```
LL Road Frame - Red, 44    Road Frames    LL Road Frame
LL Road Frame - Red, 48    Road Frames    LL Road Frame
ML Road Frame - Red, 44    Road Frames    ML Road Frame
...
```

## 🎓 Learning Objectives

This project demonstrates:
- LINQ query syntax
- Join operations with multiple tables
- Working with in-memory collections
- Entity relationship modeling
- Anonymous type projections
- Basic data querying patterns

## 📝 License

This project is available for educational purposes.

## 👤 Author

**Sheikh Ahasunul Islam**

---

**Note**: This is an educational project demonstrating LINQ fundamentals with sample product data.
