### Schema
Specify how to interpret the tuple (which is a sequence of random bits).

```cpp
#include "catalog/schema.h"
#include "catalog/column.h"

int main() {
    // Create some columns
    Column col1("id", Type::INTEGER, true);
    Column col2("name", Type::VARCHAR, false);
    Column col3("age", Type::INTEGER, true);

    std::vector<Column> columns = {col1, col2, col3};
    Schema schema(columns);
    std::cout << schema.ToString() << std::endl;

    return 0;
}
```

### Plan node
* A plan node is a component of a query execution plan. An execution plan is a tree-like structure where each node represents a step or operation in the execution of a SQL query.

* Each plan node **receives tuples from its child nodes (if any), performs its operation, and passes the result to its parent node**.

* Plan nodes like seqscan plan nodes and indexscan plan nodes have no children, as they directly read from tables. Other plan nodes may have these scan nodes as children.

### Expression
Expression can represent a wide variety of operations, such as:

* Arithmetic operations (e.g., `1 + 2`, `column1 * column2`)
* Comparison operations (e.g., `column1 > 100`, `column1 = column2`)
* Logical operations (e.g., `column1 > 100 AND column2 < 200`)
* Function calls (e.g., `SUM(column1)`, `AVG(column2)`)
* Constant values (e.g., `1`, `'hello'`)
* References to columns in a table

**Difference from plan nodes**: In a plan node, expressions are often used to specify the details of the operation. For example, a `FilterPlanNode` might use an expression to represent the filter condition, and a `ProjectionPlanNode` might use expressions to represent the columns to be included in the output.

***

### Side notes
* `inline` refers to whether a Column object is stored directly within the record or not. If a Column is inlined, it means the data of the column is stored directly in the record. If it's not inlined, it means the data is stored somewhere else and the record only contains a pointer or reference to the actual data.