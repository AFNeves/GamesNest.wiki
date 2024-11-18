# EBD: Database Specification Component

GamesNest is an online marketplace designed for gamers to easily and securely buy digital game keys for platforms like Steam, Epic Games, and Origin. A clean, user-friendly interface, simplifies the shopping experience by offering essential features like reviews, personalized recommendations, and secure payments. Tailored for casual and advanced users, GamesNest prioritizes accessibility and efficiency, making it the go-to platform for hassle-free game purchases.

## A4: Conceptual Data Model

This artifact contains the identification and description of the entities and relationships that are relevant to the database specification. 

### 1. Class Diagram

The UML diagram in Figure 1 presents the main organizational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for the GamesNest platform.

![A4ClassDiagramFinal3](uploads/307a2de0c86b5075219b6b5d0b5ac4d3/A4ClassDiagramFinal3.png)

**Figure 1:** GamesNest Conceptual Data Model.

### 2. Additional Business Rules

The following table presents additional business rules that are not directly represented in the conceptual model but are relevant to the database specification.

| Identifier | Description |
| ---------- | ----------- |
| BR01 | A product can never be deleted from the database. |
| BR02 | The deliver date of a order is when the key is opened. |
| BR03 | An user may only write one review per product. |
| BR04 | Usernames and emails must be unique across the administrator and authenticated tables. |

**Table 1:** GamesNest Business Rules

## A5: Relational Schema, Validation and Schema Refinement

The purpose of this artifact is to establish a clear relational schema for the GamesNest database. It focus on the key relations, attributes, integrity constraints, and normalization processes necessary to ensure the database's robustness and efficiency.

### 1. Relational Schema

The relational schema defines the structure of the database, including the tables, attributes, and relationships between them. The schema is derived from the conceptual model and includes the necessary constraints to ensure data integrity.

 | **UK** = UNIQUE KEY | **NN** = NOT NULL | **CK** = CHECK | **DF** = DEFAULT | **IN** = ENUM | **AS** = TYPE

| Relation Reference | Relation Compact Notation  |
|-----------|---------------|
| R01 | user(<ins>id</ins>) |
| R02 | administrator(<ins>id</ins> -\> user, first_name **NN**, last_name **NN**, username **NN** **UK** **CK** LENGTH(username) \>= 5 AND LENGTH(username) <= 20, email **NN** **UK**, password **NN**) |
| R03 | authenticated(<ins>id</ins> -\> user, first_name **NN**, last_name **NN**, username **NN** **UK** **CK** LENGTH(username) \>= 5 AND LENGTH(username) <= 20, email **NN** **UK**, password **NN**, profile_picture **NN** **DF** "default.jpeg", preferred_address **CK** preferred_address AS Address) |
| R04 | payment_method(<ins>id</ins>, provider **NN**, details **NN**, user_id -\> authenticated **NN**) |
| R05 | order(<ins>id</ins>, price **NN** **CK** price \> 0, status **NN** **DF** 'Waiting Payment' **CK** status **IN** Status, order_date **NN** **DF** CurrentTime, deliver_date **CK** deliver_date > order_date, billing_address **CK** billing_address AS Address, user_id -\> authenticated **NN** **DF** 1) |
| R06 | transaction(<ins>id</ins>, date **NN** **DF** CurrentTime, amount **NN**, provider **NN** **CK** provider **IN** Provider, status **NN** **DF** 'Completed' **CK** status **IN** Status, order_id -\> order **NN**) |
| R07 | promotion(<ins>id</ins>, name **NN** **UK**, description **NN**) |
| R08 | discount(<ins>id</ins>, name **NN** **UK**, percentage **NN** **CK** percentage \> 0 AND percentage \< 1, start_date **NN** **DF** CurrentTime, end_date **NN** **CK** end_date \> start_date, promotion_id -\> promotion) |
| R09 | product(<ins>id</ins>, title **NN** **UK**, description **NN**, images **NN**, type **NN** **CK** type **IN** ProductType, platform **NN** **CK** platform **IN** Platform, region **NN** **CK** region **IN** Region, price **NN** **CK** price \> 0, rating **CK** rating \>= 0 AND rating \<= 5, visibility **NN** **DF** True, discount_id -\> discount) |
| R10 | product_key(<ins>id</ins>, key **NN** **UK**, receipt, product_id -\> product **NN**, order_id -\> order) |
| R11 | category(<ins>id</ins>, name **NN** **UK**, description **NN**) |
| R12 | product_in_category((<ins>product_id, category_id</ins>)-\> (product **NN**, category **NN**)) |
| R13 | shopping_cart_item((<ins>user_id, product_id</ins>) -\> (authenticated **NN**, product **NN**), quantity **NN** **DF** 1 **CK** quantity \>= 1) |
| R14 | wishlist((<ins>user_id, product_id</ins>) -\> (authenticated **NN**, product **NN** )) |
| R15 | review(<ins>id</ins>, text **NN**, rating **NN** **CK** rating \>= 0 AND rating \<= 5, review_date **NN** **DF** CurrentTime, product_id -\> product **NN**, user_id -\> authenticated **NN** **DF** 1 , (product_id, user_id) **UK**) |
| R16 | notification(<ins>id</ins>, title **NN**, message **NN**) |
| R17 | notified((<ins>user_id, notification_id</ins>) -\> (authenticated **NN**, notification **NN**)) |

**Table 2:** GamesNest Relational Schema.

### 2. Domains

The following table specifies additional domains used in the relational schema, providing detailed definitions and constraints for various fields.

| Domain Name | Domain Specification |
|-------|---------|
| CurrentTime | TIMESTAMP DEFAULT now() |
| Provider | ENUM ('Card', 'PayPal', 'MBWay', 'Revolut') |
| ProductType | ENUM ('Game', 'DLC', 'Game Points', 'Subscription') |
| Region | ENUM (‘Global’, ‘Europe’, ‘North America’, ‘South America’, ‘Africa’, ‘Asia’, ‘Oceania’) |
| Status | ENUM ('Completed', 'Rejected', 'Waiting Payment', 'Waiting Key', 'Waiting Delivery', 'Delivered') |
| Platform | ENUM (‘Steam’, ‘Xbox Live’, ‘Ubisoft Connect’, ‘Origin’, ‘Nintendo’, ‘PSN’, ‘Epic Games’, ‘Rockstar Games Launcher’, ‘Windows Store’) |
| Address | TYPE (address_line TEXT, district VARCHAR(255), city VARCHAR(255), postal_code VARCHAR(255), country VARCHAR(255), phone_number VARCHAR(255) |

**Table 3:** GamesNest Domains.

### 3. Schema Validation

The schema validation process ensures that the relational schema is free of anomalies and adheres to the normalization rules. The following tables present the functional dependencies, keys, and normal forms for each relation in the GamesNest database.

| **TABLE R01** | User |
| ------------- | ---- |
| **Keys** | {id} |
| **Functional Dependencies** | None |
| **Normal Form** | BCNF |

| **TABLE R02** | Administrator |
| ------------- | ------------- |
| **Keys** | {id}, {username}, {email} |
| **Functional Dependencies** |  |
| FD0201 | {id} -\> {first_name, last_name, username, email, password} |
| FD0202 | {username} -\> {id, first_name, last_name, email, password} |
| FD0203 | {email} -\> {id, first_name, last_name, username, password} |
| **Normal Form** | BCNF |

| **TABLE R03** | Authenticated |
| ------------- | ------------- |
| **Keys** | {id}, {username}, {email} |
| **Functional Dependencies** |  |
| FD0301 | {id} -\> {first_name, last_name, username, email, password, profile_pictures, preferred_address} |
| FD0302 | {username} -\> {id, first_name, last_name, email, password, profile_pictures, preferred_address} |
| FD0303 | {email} -\> {id, first_name, last_name, username, password, profile_pictures, preferred_address} |
| **Normal Form** | BCNF |

| **TABLE R04** | Payment Method |
| ------------- | -------------- |
| **Keys** | {id} |
| **Functional Dependencies** |  |
| FD0401 | {id} -\> {provider, details, user_id} |
| **Normal Form** | BCNF |

| **TABLE R05** | Order |
| ------------- | ----- |
| **Keys** | {id}, {user_id, order_date} |
| **Functional Dependencies** |  |
| FD0501 | {id} -\> {price, status, order_date, deliver_date, billing_address, user_id} |
| FD0502 | {user_id, order_date} -\> {id, price, status, deliver_date, billing_address} |
| **Normal Form** | BCNF |

| **TABLE R06** | Transaction |
| ------------- | ----------- |
| **Keys** | {id}, {order_id} |
| **Functional Dependencies** |  |
| FD0601 | {id} -\> {date, amount, provider, status, order_id} |
| FD0602 | {order_id} -\> {id, date, amount, provider, status} |
| **Normal Form** | BCNF |

| **TABLE R07** | Promotion |
| ------------- | --------- |
| **Keys** | {id}, {name} |
| **Functional Dependencies** |  |
| FD0701 | {id} -\> {name, description} |
| FD0702 | {name} -\> {id, description} |
| **Normal Form** | BCNF |

| **TABLE R08** | Discount |
| ------------- | -------- |
| **Keys** | {id}, {name}, {promotion_id, percentage} |
| **Functional Dependencies** |  |
| FD0801 | {id} -\> {name, percentage, start_date, end_date, promotion_id} |
| FD0802 | {name} -\> {id, percentage, start_date, end_date, promotion_id} |
| **Normal Form** | BCNF |

| **TABLE R09** | Product |
| ------------- | ------- |
| **Keys** | {id}, {title} |
| **Functional Dependencies** |  |
| FD0901 | {id} -\> {title, description, images, type, platform, region, price, rating, visibility, discount_id} |
| FD0902 | {title} -\> {id, description, images, type, platform, region, price, rating, visibility, discount_id} |
| **Normal Form** | BCNF |

| **TABLE R10** | Product Key |
| ------------- | ----------- |
| **Keys** | {id}, {key}, {order_id, product_id} |
| **Functional Dependencies** |  |
| FD1001 | {id} -\> {key, receipt, product_id, order_id} |
| FD1002 | {key} -\> {id, receipt, product_id, order_id} |
| FD1003 | {order_id, product_id} -\> {id, key, receipt} |
| **Normal Form** | BCNF |

| **TABLE R11** | Category |
| ------------- | -------- |
| **Keys** | {id}, {name} |
| **Functional Dependencies** |  |
| FD1101 | {id} -\> {name, description} |
| FD1102 | {name} -\> {id, description} |
| **Normal Form** | BCNF |

| **TABLE R12** | Product In Category |
| ------------- | ------------------- |
| **Keys** | {product_id, category_id} |
| **Functional Dependencies** | None |
| **Normal Form** | BCNF |

| **TABLE R13** | Shopping Cart Item |
| ------------- | ------------------ |
| **Keys** | {user_id, product_id} |
| **Functional Dependencies** |  |
| FD1301 | {product_id, user_id} -\> {quantity} |
| **Normal Form** | BCNF |

| **TABLE R14** | Wishlist |
| ------------- | -------- |
| **Keys** | {user_id, product_id}|
| **Functional Dependencies** | None |
| **Normal Form** | BCNF |

| **TABLE R15** | Review |
| ------------- | ------ |
| **Keys** | {id}, {product_id, user_id} |
| **Functional Dependencies** |  |
| FD1501 | {id} -\> {text, rating, review_date, product_id, user_id} |
| FD1502 | {product_id, user_id} -\> {id, text, rating, review_date} |
| **Normal Form** | BCNF |

| **TABLE R16** | Notification |
| ------------- | ------------ |
| **Keys** | {id} |
| **Functional Dependencies** |  |
| FD1601 | {id} -\> {title, message} |
| **Normal Form** | BCNF |

| **TABLE R17** | Notified |
| ------------- | -------- |
| **Keys** | {user, notification_id} |
| **Functional Dependencies** | None |
| **Normal Form** | BCNF |

**Tables 4 to 20:** Schema Validation Tables

The schema is in **Boyce-Codd Normal Form** (BCNF) because it satisfies the core condition of BCNF: For every non-trivial functional dependency *(X → Y)*, X must be a superkey. Since this condition holds for every table, the entire schema is in BCNF.

## A6: Indexes, Triggers, Transactions and Database Population

This artifact aims to define the database workload, propose performance and full-text search indices, establish triggers for data integrity and automated updates, and outline critical transactions to maintain the integrity of the database.

### 1. Database Workload

This section provides an analysis of the predicted system load for the database. It includes an estimate of the number of tuples for each relation and their expected growth rates.

| **Relation Reference** | **Relation Name**   | **Order of Magnitude**       | **Estimated Growth** |
| ---------------------- | ------------------- | ---------------------------- | -------------------- |
| R01                    | users               | 10k (tens of thousands)      | tens per day         |
| R02                    | administrator       | 10 (tens)                    | no growth            |
| R03                    | authenticated       | 10k (tens of thousands)      | tens per day         |
| R04                    | payment_methods     | 10k (tens of thousands)      | units per day        |
| R05                    | orders              | 100k (hundreds of thousands) | hundreds per day     |
| R06                    | transaction         | 100k (hundreds of thousands) | hundreds per day     |
| R07                    | promotion           | 100 (hundreds)               | units per month      |
| R08                    | discount            | 1k (thousands)               | tens per month       |
| R09                    | product             | 1k (thousands)               | units per week       |
| R10                    | product_key         | 1M (millions)                | hundreds per week    |
| R11                    | category            | 100 (hundreds)               | units per year       |
| R12                    | product_in_category | 10k (tens of thousands)      | tens per week        |
| R13                    | shopping_cart       | 10k (tens of thousands)      | units per day        |
| R14                    | wishlist            | 100k (hundreds of thousands) | tens per day         |
| R15                    | review              | 10k (tens of thousands)      | tens per day         |
| R16                    | notification        | 1k (thousands)               | tens per day         |
| R17                    | notified            | 100k (hundreds of thousands) | thousands per day    |

**Table 21:** GamesNest Database Workload

### 2. Proposed Indices

This section outlines the proposed indices for the GamesNest database. It includes performance indices to optimize query execution and full-text search indices to enhance search capabilities.

#### 2.1. Performance Indices

This section details the performance indices implemented in the database to optimize query execution and enhance overall system performance.

<table>
<tr>
<th>Index</th>
<td>IDX01</td>
</tr>
<tr>
<th>Relation</th>
<td>orders</td>
</tr>
<tr>
<th>Attribute</th>
<td>user_id</td>
</tr>
<tr>
<th>Type</th>
<td>Hash</td>
</tr>
<tr>
<th>Cardinality</th>
<td>High</td>
</tr>
<tr>
<th>Clustering</th>
<td>No</td>
</tr>
<tr>
<th>Justification</th>
<td>Since the orders table experiences frequent inserts and removals, there was no benefit in using clustering, as it would require constant re-clustering and introduce significant overhead. With that in mind, the most common way of querying the orders table is by user_id, using an equality comparison, and so, a hash type index was selected for its efficiency in such operations.</td>
</td>
</tr>
<tr>
<th colspan="2">SQL code</th>
</tr>
<tr>
<td colspan="2">

```sql
CREATE INDEX orders_idx ON orders USING hash(user_id);
```

</td>
</tr>
</table>

**Table 22:** Hash Index on Orders

<table>
<tr>
<th>Index</th>
<td>IDX02</td>
</tr>
<tr>
<th>Relation</th>
<td>transaction</td>
</tr>
<tr>
<th>Attribute</th>
<td>order_id</td>
</tr>
<tr>
<th>Type</th>
<td>Hash</td>
</tr>
<tr>
<th>Cardinality</th>
<td>High</td>
</tr>
<tr>
<th>Clustering</th>
<td>No</td>
</tr>
<tr>
<th>Justification</th>
<td>Since the transaction table follows the order table, it is logic to create a index for it. As the order table searches for an user_id, the transaction seeks a order_id. For that reason, no clustering was applied due to the high volatility of the data, and with that a hash type was selected. The hash type also benefits from the fact that equality operations are the only type to be performed.</td>
</tr>
<tr>
<th colspan="2">SQL code</th>
</tr>
<tr>
<td colspan="2">

```sql
CREATE INDEX transaction_idx ON transaction USING hash(order_id);
```

</td>
</tr>
</table>

**Table 23:** Hash Index on Transaction

<table>
<tr>
<th>Index</th>
<td>IDX03</td>
</tr>
<tr>
<th>Relation</th>
<td>product_key</td>
</tr>
<tr>
<th>Attribute</th>
<td>order_id, product_id</td>
</tr>
<tr>
<th>Type</th>
<td>B-Tree</td>
</tr>
<tr>
<th>Cardinality</th>
<td>High</td>
</tr>
<tr>
<th>Clustering</th>
<td>No</td>
</tr>
<tr>
<th>Justification</th>
<td>For this table, we wanted to optimize the search for a product key based on the order_id and product_id. Since the order_id is going to be altered when a user buys a product, clustering would not be beneficial, as it would require constant re-clustering. For that same reason, knowing that hash indexes do not support multicolumn indexes, a B-tree index was selected, as it is the most suitable for this scenario.</td>
</tr>
<tr>
<th colspan="2">SQL code</th>
</tr>
<tr>
<td colspan="2">

```sql
CREATE INDEX product_key_idx ON product_key USING btree(order_id, product_id);
```

</td>
</tr>
</table>

**Table 24:** B-Tree Index on Product Key

#### 2.2. Full-Text Search Indices

This section details the full-text search indices implemented in the database to enhance search capabilities and improve the efficiency of text-based queries.

<table>
<tr>
<th>Index</th>
<td>IDX11</td>
</tr>
<tr>
<th>Relation</th>
<td>product</td>
</tr>
<tr>
<th>Attribute</th>
<td>title, region, platform, description</td>
</tr>
<tr>
<th>Type</th>
<td>GIN</td>
</tr>
<tr>
<th>Clustering</th>
<td>No</td>
</tr>
<tr>
<th>Justification</th>
<td>To provide full-text search capabilities when searching for products based on their title, region, platform, or description. The index is of type GIN to support full-text search operations efficiently and doesn't require clustering as the search is not based on a specific order.</td>
</tr>
<tr>
<th colspan="2">SQL code</th>
</tr>
<tr>
<td colspan="2">

```sql
ALTER TABLE product
ADD COLUMN tsvectors TSVECTOR;

CREATE FUNCTION product_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
            setweight(to_tsvector('english', NEW.title), 'A') ||
            setweight(to_tsvector('english', NEW.region), 'B') ||
            setweight(to_tsvector('english', NEW.platform), 'C') ||
            setweight(to_tsvector('english', NEW.description), 'D')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.title <> OLD.title OR NEW.description <> OLD.description
            OR NEW.region <> OLD.region OR NEW.platform <> OLD.platform) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('english', NEW.title), 'A') ||
                setweight(to_tsvector('english', NEW.region), 'B') ||
                setweight(to_tsvector('english', NEW.platform), 'C') ||
                setweight(to_tsvector('english', NEW.description), 'D')
            );
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER product_search_update
    BEFORE INSERT OR UPDATE ON product
    FOR EACH ROW
    EXECUTE PROCEDURE product_search_update();

CREATE INDEX product_search_idx ON product USING GIN(tsvectors);
```
</td>
</tr>
</table>

**Table 25:** Full-Text Search Index on Product

### 3. Triggers

This section outlines the triggers implemented in the database to ensure data integrity and automate updates. The triggers are designed to enforce business rules and maintain the consistency of the database.

<table>
  <tr>
    <th>Trigger</th>
    <td>TRIGGER01</td>
  </tr>
  <tr>
    <th>Description</th>
    <td>Since a product rating is the average of all reviews, this trigger updates the product rating whenever a new review is added or updated.</td>
  </tr>
  <tr>
    <th colspan="2">SQL Code</th>
  </tr>
  <tr>
    <td colspan="2">
  
```sql
CREATE OR REPLACE FUNCTION update_product_rating()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE product
    SET rating = (
        SELECT AVG(rating) FROM review WHERE product_id = NEW.product_id
    )
    WHERE id = NEW.product_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_product_rating
AFTER INSERT OR UPDATE ON review
FOR EACH ROW EXECUTE FUNCTION update_product_rating();
```

</td>
</tr>
</table>

**Table 26:** Trigger to Update Product Rating

<table>
  <tr>
    <th>Trigger</th>
    <td>TRIGGER02</td>
  </tr>
  <tr>
    <th>Description</th>
    <td>Since a transaction is required to prove the payment of an order, this trigger updates the status of an order to 'Waiting Delivery' when the transaction is markeded as 'Completed' and the amount matches the order price.</td>
  </tr>
  <tr>
    <th colspan="2">SQL Code</th>
  </tr>
  <tr>
    <td colspan="2">
  
```sql
CREATE OR REPLACE FUNCTION update_order_status()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'Completed' AND NEW.amount = (SELECT price FROM orders WHERE id = NEW.order_id) THEN
        UPDATE orders
        SET status = 'Waiting Delivery'
        WHERE id = NEW.order_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_order_status
AFTER INSERT ON transaction
FOR EACH ROW
EXECUTE FUNCTION update_order_status();
```

</td>
</tr>
</table>

**Table 27:** Trigger to Update Order Status

<table>
  <tr>
    <th>Trigger</th>
    <td>TRIGGER03</td>
  </tr>
  <tr>
    <th>Description</th>
    <td>When a product is marked as 'Delivered', this trigger sets the deliver date to the current timestamp.</td>
  </tr>
  <tr>
    <th colspan="2">SQL Code</th>
  </tr>
  <tr>
    <td colspan="2">
  
```sql
CREATE OR REPLACE FUNCTION set_deliver_date()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'Delivered' THEN
        NEW.deliver_date = now();
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_set_deliver_date
BEFORE UPDATE ON orders
FOR EACH ROW
EXECUTE FUNCTION set_deliver_date();
```

</td>
</tr>
</table>

**Table 28:** Trigger to Set Deliver Date

### 4. Transactions

This section outlines the critical transactions implemented in the database to ensure data integrity and consistency. Transactions are sequences of operations performed as a single logical unit of work, which are crucial for maintaining the integrity of the database, especially in multi-user environments.

<table>
<tr>
<th>Transaction Name</th>
<td>Delete User</td>
</tr>
<tr>
<th>Justification</th>
<td>This transaction removes all records associated with a specific user, ensuring the database maintains referential integrity when a user is deleted.</td>
</tr>
<tr>
<th>Isolation Level</th>
<td>SERIALIZABLE</td>
</tr>
<tr>
<th colspan="2">Complete SQL Code</th>
</tr>
<tr>
<td colspan="2">

```sql
CREATE OR REPLACE PROCEDURE delete_user(user_to_delete INT)
LANGUAGE plpgsql
AS $$
BEGIN
    BEGIN TRANSACTION;
    SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ;

    DELETE FROM notified
    WHERE user_id = user_to_delete;

    UPDATE review
    SET user_id = 1
    WHERE user_id = user_to_delete;

    DELETE FROM wishlist
    WHERE user_id = user_to_delete;

    DELETE FROM shopping_cart
    WHERE user_id = user_to_delete;

    DELETE FROM payment_methods
    WHERE user_id = user_to_delete;

    UPDATE orders
    SET user_id = 1
    WHERE user_id = user_to_delete;

    DELETE FROM authenticated
    WHERE id = user_to_delete;

    COMMIT;
    END TRANSACTION;

    RAISE NOTICE 'User % was deleted successfully', user_to_delete;

EXCEPTION
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Error occurred while deleting user %: %', user_to_delete, SQLERRM;
END;
$$;
```

</td>
</tr>
</table>

**Table 29:** Transaction to Delete User

<table>
<tr>
<th>Transaction Name</th>
<td>Apply Promotion to All Products</td>
</tr>
<tr>
<th>Justification</th>
<td>This transaction applies any active discount to all eligible products, updating prices based on a specified discount rate.</td>
</tr>
<tr>
<th>Isolation Level</th>
<td>READ COMMITTED</td>
</tr>
<tr>
<th colspan="2">Complete SQL Code</th>
</tr>
<tr>
<td colspan="2">

```sql
CREATE OR REPLACE PROCEDURE apply_promotion_price()
LANGUAGE plpgsql
AS $$
DECLARE
    original_price DECIMAL(5,2);
    discount_percentage DECIMAL(3,2);
    start_date TIMESTAMP;
    end_date TIMESTAMP;
    promotion_id INT;
    product_rec RECORD;
BEGIN
    BEGIN TRANSACTION;
    SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

    FOR product_rec IN 
        SELECT p.id, p.price, d.percentage, d.start_date, d.end_date
        FROM product p
        JOIN discount d ON p.discount_id = d.id
        WHERE d.start_date <= CURRENT_TIMESTAMP AND d.end_date >= CURRENT_TIMESTAMP
    LOOP
        original_price := product_rec.price;
        discount_percentage := product_rec.percentage;

        UPDATE product
        SET price = original_price * (1 - discount_percentage)
        WHERE id = product_rec.id;

        RAISE NOTICE 'Applied discount of % to product %: new price is %', 
                     discount_percentage, product_rec.id, original_price * (1 - discount_percentage);
    END LOOP;

    IF NOT FOUND THEN
        RAISE NOTICE 'No active promotions; no products were updated.';
    END IF;

    COMMIT;
    END TRANSACTION;

EXCEPTION
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Error applying promotions: %', SQLERRM;
END;
$$;
```

</td>
</tr>
</table>

**Table 30:** Transaction to Apply Promotion to All Products

## Annex A. SQL Code

This section provides the SQL scripts necessary to create and manage the database schema, indices, triggers, and other database objects for the GamesNest platform.

### A.1. Database Schema

```sql
-----------------------------------------
-- DROP AND CREATE SCHEMA
-----------------------------------------

DROP SCHEMA IF EXISTS lbaw24105 CASCADE;
CREATE SCHEMA IF NOT EXISTS lbaw24105;
SET search_path TO lbaw24105;

-----------------------------------------
-- DROP TABLES/TYPES TO AVOID ERRORS
-----------------------------------------

DROP TABLE IF EXISTS users CASCADE;
DROP TABLE IF EXISTS payment_methods CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS transactions CASCADE;
DROP TABLE IF EXISTS promotions CASCADE;
DROP TABLE IF EXISTS discounts CASCADE;
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS product_keys CASCADE;
DROP TABLE IF EXISTS categories CASCADE;
DROP TABLE IF EXISTS product_in_category CASCADE;
DROP TABLE IF EXISTS shopping_cart CASCADE;
DROP TABLE IF EXISTS wishlist CASCADE;
DROP TABLE IF EXISTS reviews CASCADE;
DROP TABLE IF EXISTS notifications CASCADE;
DROP TABLE IF EXISTS users_notified CASCADE;

DROP TYPE IF EXISTS address CASCADE;
DROP TYPE IF EXISTS provider CASCADE;
DROP TYPE IF EXISTS product_type CASCADE;
DROP TYPE IF EXISTS region CASCADE;
DROP TYPE IF EXISTS status CASCADE;
DROP TYPE IF EXISTS platform CASCADE;

-----------------------------------------
-- CREATE TYPES
-----------------------------------------

CREATE TYPE address AS (
    address_line TEXT,
    district VARCHAR(255),
    city VARCHAR(255),
    postal_code VARCHAR(255),
    country VARCHAR(255),
    phone_number VARCHAR(255)
);

CREATE TYPE provider AS ENUM ('Card', 'PayPal', 'MBWay', 'Revolut');

CREATE TYPE product_type AS ENUM ('Game', 'DLC', 'Game Points', 'Subscription');

CREATE TYPE region AS ENUM('Global', 'Europe', 'North America', 'South America', 'Africa', 'Asia', 'Oceania');

CREATE TYPE status AS ENUM ('Completed', 'Rejected', 'Waiting Payment', 'Waiting Key', 'Waiting Delivery', 'Delivered');

CREATE TYPE platform AS ENUM ('Steam','Xbox Live', 'Ubisoft Connect', 'Origin', 'Nintendo', 'PSN', 'Epic Games', 'Rockstar Games Launcher', 'Windows Store');

-----------------------------------------
-- CREATE TABLES
-----------------------------------------

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(255) NOT NULL,
    last_name VARCHAR(255) NOT NULL,
    username VARCHAR(255) NOT NULL CONSTRAINT auth_username_uk UNIQUE,
    email VARCHAR(255) NOT NULL CONSTRAINT auth_email_uk UNIQUE,
    password VARCHAR(255) NOT NULL,
    profile_picture TEXT NOT NULL DEFAULT 'default.jpg',
    preferred_address address,
    is_admin BOOLEAN NOT NULL DEFAULT FALSE,
    CONSTRAINT auth_username_length CHECK (LENGTH(username) >= 5 AND LENGTH(username) <= 20)
);

CREATE TABLE payment_methods (
    id SERIAL PRIMARY KEY,
    provider provider NOT NULL,
    details TEXT NOT NULL,
    user_id INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    price DECIMAL(5,2) NOT NULL,
    status status NOT NULL DEFAULT 'Waiting Payment',
    order_date TIMESTAMP NOT NULL DEFAULT now(),
    deliver_date TIMESTAMP,
    billing_address address,
    user_id INT NOT NULL DEFAULT 1,
    CONSTRAINT order_price_ck CHECK (price > 0),
    CONSTRAINT order_delivery_date_ck CHECK (deliver_date > order_date),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET DEFAULT
);

CREATE TABLE transactions (
    id SERIAL PRIMARY KEY,
    date TIMESTAMP NOT NULL DEFAULT now(),
    amount DECIMAL(5,2) NOT NULL,
    provider provider NOT NULL,
    status status NOT NULL DEFAULT 'Completed',
    order_id INT NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE
);

CREATE TABLE promotions (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL CONSTRAINT promotion_name_uk UNIQUE,
    description TEXT NOT NULL
);

CREATE TABLE discounts (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL CONSTRAINT discount_name_uk UNIQUE,
    percentage DECIMAL(3,2) NOT NULL,
    start_date TIMESTAMP NOT NULL DEFAULT now(),
    end_date TIMESTAMP NOT NULL,
    promotion_id INT,
    CONSTRAINT discount_dates_ck CHECK (end_date > start_date),
    CONSTRAINT discount_percent_ck CHECK (percentage > 0 AND percentage < 1),
    FOREIGN KEY (promotion_id) REFERENCES promotions(id) ON DELETE CASCADE
);

CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL CONSTRAINT product_title_uk UNIQUE,
    description TEXT NOT NULL,
    images TEXT NOT NULL,
    type product_type NOT NULL,
    platform platform NOT NULL,
    region region NOT NULL,
    price DECIMAL(5,2) NOT NULL,
    rating DECIMAL(3,2),
    visibility BOOLEAN NOT NULL DEFAULT TRUE,
    discount_id INT,
    CONSTRAINT product_price_ck CHECK (price > 0),
    CONSTRAINT product_rating_ck CHECK (rating >= 0 AND rating <= 5),
    FOREIGN KEY (discount_id) REFERENCES discounts(id) ON DELETE SET NULL
);

CREATE TABLE product_keys (
    id SERIAL PRIMARY KEY,
    key VARCHAR(255) NOT NULL CONSTRAINT product_key_uk UNIQUE,
    order_id INT,
    product_id INT NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
);

CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL CONSTRAINT category_name_uk UNIQUE,
    description TEXT NOT NULL
);

CREATE TABLE product_in_category (
    product_id INT NOT NULL,
    category_id INT NOT NULL,
    PRIMARY KEY (product_id, category_id),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE CASCADE
);

CREATE TABLE shopping_cart (
    quantity INT NOT NULL DEFAULT 1,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    PRIMARY KEY (user_id, product_id),
    CONSTRAINT shopping_cart_item_quantity_ck CHECK (quantity >= 1),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE wishlist (
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    PRIMARY KEY (user_id, product_id),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE reviews (
    id SERIAL PRIMARY KEY,
    text TEXT NOT NULL,
    rating DECIMAL(3,2) NOT NULL,
    review_date TIMESTAMP NOT NULL DEFAULT now(),
    product_id INT NOT NULL,
    user_id INT NOT NULL DEFAULT 1,
    CONSTRAINT review_duplicated_ck UNIQUE (product_id, user_id),
    CONSTRAINT review_rating_ck CHECK (rating >= 0 AND rating <= 5),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET DEFAULT
);

CREATE TABLE notifications (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL
);

CREATE TABLE users_notified (
    user_id INT NOT NULL,
    notification_id INT NOT NULL,
    PRIMARY KEY (user_id, notification_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (notification_id) REFERENCES notifications(id) ON DELETE CASCADE
);

-----------------------------------------
-- PERFORMANCE INDEXES
-----------------------------------------

CREATE INDEX orders_idx ON orders USING hash(user_id);

CREATE INDEX product_key_idx ON product_keys USING btree(order_id, product_id);

CREATE INDEX transaction_idx ON transactions USING hash(order_id);

-----------------------------------------
-- FULL-TEXT SEARCH INDEX
-----------------------------------------

ALTER TABLE products
ADD COLUMN tsvectors TSVECTOR;

CREATE FUNCTION product_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
            setweight(to_tsvector('english', NEW.title), 'A') ||
            setweight(to_tsvector('english', NEW.region), 'B') ||
            setweight(to_tsvector('english', NEW.platform), 'C') ||
            setweight(to_tsvector('english', NEW.description), 'D')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.title <> OLD.title OR NEW.description <> OLD.description
            OR NEW.region <> OLD.region OR NEW.platform <> OLD.platform) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('english', NEW.title), 'A') ||
                setweight(to_tsvector('english', NEW.region), 'B') ||
                setweight(to_tsvector('english', NEW.platform), 'C') ||
                setweight(to_tsvector('english', NEW.description), 'D')
            );
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER product_search_update
    BEFORE INSERT OR UPDATE
    ON products
    FOR EACH ROW
EXECUTE PROCEDURE product_search_update();

CREATE INDEX product_search_idx ON products USING GIN(tsvectors);

-----------------------------------------
-- TRIGGERS
-----------------------------------------

-- TRIGGER01

CREATE OR REPLACE FUNCTION update_product_rating()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE products
    SET rating = (
        SELECT AVG(rating) FROM reviews WHERE product_id = NEW.product_id
    )
    WHERE id = NEW.product_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_product_rating
    AFTER INSERT OR UPDATE OR DELETE
    ON reviews
    FOR EACH ROW
EXECUTE FUNCTION update_product_rating();

-- TRIGGER02

CREATE OR REPLACE FUNCTION update_order_status()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'Completed' AND NEW.amount = (SELECT price FROM orders WHERE id = NEW.order_id) THEN
        UPDATE orders
        SET status = 'Waiting Delivery'
        WHERE id = NEW.order_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_order_status
    AFTER INSERT
    ON transactions
    FOR EACH ROW
EXECUTE FUNCTION update_order_status();

-- TRIGGER03

CREATE OR REPLACE FUNCTION ensure_cart_stock()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM product_keys WHERE product_id = NEW.product_id AND order_id IS NULL) < NEW.quantity THEN
        RAISE EXCEPTION 'Not enough stock available for product ID %.', NEW.product_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_ensure_cart_stock
    BEFORE INSERT OR UPDATE
    ON shopping_cart
    FOR EACH ROW
EXECUTE FUNCTION ensure_cart_stock();

-- TRIGGER04

CREATE FUNCTION ensure_discount_overlap()
RETURNS TRIGGER AS $$
DECLARE
    overlap_counter INT;
BEGIN
    SELECT COUNT(*) INTO overlap_counter
    FROM discounts
    WHERE promotion_id = NEW.promotion_id AND NEW.start_date < end_date;

    IF overlap_counter != 0 THEN
        RAISE EXCEPTION 'Overlapping discounts detected for promotion ID %.', NEW.promotion_id;
    END IF;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_ensure_discount_overlap
    BEFORE INSERT OR UPDATE
    ON discounts
    FOR EACH ROW
EXECUTE FUNCTION ensure_discount_overlap();
```

### A.2. Database Population

```sql
SET search_path TO lbaw24105;

INSERT INTO administrator (first_name, last_name, username, email, password)
VALUES
    ('Afonso', 'Neves', 'ANeves', 'up202108884@up.pt', 'afonsoneves123'),
    ('Andre', 'Pinto', 'APinto', 'up202108856@up.pt', 'andrepinto123'),
    ('Beatriz', 'Oliveira', 'BOliveira', 'up202204353@up.pt', 'beatrizoliveira123'),
    ('Victor', 'Velasco', 'VVelasco', 'up202401431@up.pt', 'vitorvelasco123');

INSERT INTO authenticated (first_name, last_name, username, email, password) 
VALUES
    ('Phyllys', 'Sweatland', 'psweatland60808', 'phyllys.sweatland@bellsouth.net', 'O7XuL!*71*!T8!*'),
    ('Jena', 'Hush', 'jhush56742', 'jena.hush@hotmail.co.uk', '53*K#2o!%!#6'),
    ('Sam', 'Beedon', 'sbeedon23501', 'sam.beedon@yahoo.com', '*y*&!k4$w1*N*4'),
    ('Prissie', 'Novic', 'pnovic28758', 'prissie.novic@yahoo.com', '*%d4*!!#J#V!'),
    ('James', 'Carter', 'jcarter21', 'james.c4rter@gmail.com', 'tobysplash82'),
    ('Leroi', 'Naismith', 'lnaismith55963', 'leroi.naismith@gmail.com', 'r!n!*u0!U%4!'),
    ('Skye', 'Tune', 'stune52338', 'skye.tune@hotmail.com', 'q&!2!lv*!&*!!'),
    ('Sheffield', 'Errington', 'serrington44687', 'sheffield.errington@hotmail.com', '5!4*!*0!'),
    ('Obadias', 'Shortt', 'oshortt18768', 'obadias.shortt@yahoo.com', '41%ze!X9'),
    ('Iver', 'Lynn', 'ilynn42682', 'iver.lynn@yahoo.com', '9Y*s!c*Z#$$p');

INSERT INTO category (name, description) 
VALUES
    ('Action', 'Fast-paced games focused on physical challenges, including combat and quick reflexes.'),
    ('Adventure', 'Games that involve exploration and puzzle-solving in an immersive narrative-driven environment.'),
    ('Role-Playing', 'Games where players assume the roles of characters in a fictional world, often with complex storylines and character development.'),
    ('Simulation', 'Games that mimic real-world activities or processes, offering realistic gameplay and environments.'),
    ('Strategy', 'Games that emphasize strategic thinking, resource management, and tactical decision-making.'),
    ('Sports', 'Games that simulate real-world sports, allowing players to compete in various athletic events.'),
    ('Puzzle', 'Games that involve solving puzzles or brain teasers, often focusing on logic and problem-solving.'),
    ('Multiplayer', 'Games that allow multiple players to interact and compete with each other in real-time.'),
    ('Horror', 'Games designed to create fear or anxiety, often featuring a dark, eerie atmosphere and suspenseful gameplay.'),
    ('Platformer', 'Games where players navigate characters across various platforms, often with jumping and timing challenges.'),
    ('Open World', 'Games set in expansive worlds with a high degree of freedom to explore, complete missions, and interact with the environment.'),
    ('Indie', 'Games developed by small independent studios, often with unique artistic styles and innovative gameplay mechanics.'),
    ('Racing', 'Games that focus on speed, control, and competition in various racing scenarios and tracks.'),
    ('Battle Royale', 'A genre where players fight to be the last one standing in a large, shrinking map with a variety of weapons and strategies.'),
    ('Fighting', 'Games that involve close combat between characters, often with a focus on moves, combos, and competitive play.'),
    ('Survival', 'Games where players must gather resources, manage health, and overcome environmental challenges to survive.'),
    ('Educational', 'Games designed to teach or reinforce knowledge and skills, often targeted at younger audiences.'),
    ('Rhythm', 'Games that require players to match their actions to the rhythm of music, often with timing-based gameplay.'),
    ('First-Person Shooter', 'Games that emphasize combat from a first-person perspective, often featuring shooting mechanics and intense action.'),
    ('Third-Person Shooter', 'Games where players control characters from a third-person perspective while engaging in shooting-based combat.');

INSERT INTO orders (price, status, order_date, deliver_date, billing_address, user_id)
VALUES
    (5.99, 'Delivered', '2024-07-20 19:22:40', '2024-07-22 07:24:53', ROW('9742 Wellesly Place','New York','New York City','10009','United States','+1 170 063 0041'), 8),
    (24.99, 'Waiting Delivery', '2024-02-17 18:32:54', '2024-02-19 06:35:07', ROW('7553 Key Deer Path','Michigan','Saginaw','48604','United States','+1 873 034 0024'), 6),
    (2.49, 'Delivered', '2024-04-26 09:20:21', '2024-04-27 21:22:34', ROW('7250 Gaffney Street', 'Laurel', 'Laurel', 'Maryland', '20709', 'United States', '+1 176 091 2911'), 9),
    (2.49, 'Delivered', '2024-07-09 20:28:05', '2024-07-11 08:30:18', ROW('1655 Lintz Lane','California','Sacramento','94207','United States','+1 747 096 0005'), 7),
    (2.79, 'Completed', '2024-09-14 09:17:21', '2024-09-15 21:19:34', ROW('9742 Wellesly Place','New York','New York City','10009','United States','+1 170 063 0041'), 8),
    (49.99, 'Delivered', '2024-01-01 02:40:24', '2024-01-02 14:42:37', ROW('9742 Wellesly Place','New York','New York City','10009','United States','+1 170 063 0041'), 8),
    (7.99, 'Delivered', '2024-09-22 11:07:19', '2024-09-23 23:09:32', ROW('5137 Castro Court','Georgia','Norcross','30092','United States','+1 972 021 0035'), 14),
    (49.99, 'Delivered', '2023-11-24 14:31:17', '2023-11-26 02:33:30', ROW('5137 Castro Court','Georgia','Norcross','30092','United States','+1 972 021 0035'), 14),
    (39.99, 'Completed', '2024-03-09 13:29:53', '2024-03-11 01:32:06', ROW('7553 Key Deer Path','Michigan','Saginaw','48604','United States','+1 873 034 0024'), 6),
    (4.99, 'Delivered', '2024-06-07 06:15:00', '2024-06-08 18:17:13', ROW('5137 Castro Court','Georgia','Norcross','30092','United States','+1 972 021 0035'), 14),
    (3.49, 'Delivered', '2024-06-13 13:24:04', '2024-06-15 01:26:17', ROW('1655 Lintz Lane','California','Sacramento','94207','United States','+1 747 096 0005'), 7),
    (3.99, 'Rejected', '2024-06-10 22:16:36', '2024-06-12 10:18:49', ROW('7553 Key Deer Path','Michigan','Saginaw','48604','United States','+1 873 034 0024'), 6),
    (24.99, 'Delivered', '2023-11-15 13:23:04', '2023-11-17 01:25:17', ROW('13116 Cheryl Court','Texas','Houston','77070','United States','+1 932 048 0040'), 5),
    (3.99, 'Delivered', '2023-11-27 20:12:22', '2023-11-29 08:14:35', ROW('8293 Aiken Avenue','Mississippi','Jackson','39296','United States','+1 812 060 0027'), 13),
    (49.99, 'Rejected', '2024-01-08 23:06:26', '2024-01-10 11:08:39', ROW('9742 Wellesly Place','New York','New York City','10009','United States','+1 170 063 0041'), 8),
    (89.99, 'Waiting Key', '2024-08-03 16:01:30', '2024-08-05 04:03:43', ROW('7571 Amaya Avenue','Michigan','Southfield','48076','United States','+1 462 076 0034'), 11),
    (5.99, 'Delivered', '2023-11-27 00:11:02', '2023-11-28 12:13:15', ROW('9742 Wellesly Place','New York','New York City','10009','United States','+1 170 063 0041'), 8),
    (49.99, 'Rejected', '2024-08-26 20:45:56', '2024-08-28 08:48:09', ROW('9742 Wellesly Place','New York','New York City','10009','United States','+1 170 063 0041'), 8),
    (3.99, 'Completed', '2024-01-23 16:24:45', '2024-01-25 04:26:58', ROW('6072 Yemassee Loop','Indiana','Indianapolis','46247','United States','+1 632 071 0033'), 10),
    (34.99, 'Delivered', '2024-05-07 16:29:06', '2024-05-09 04:31:19', ROW('7571 Amaya Avenue','Michigan','Southfield','48076','United States','+1 462 076 0034'), 11),
    (2.69, 'Delivered', '2024-06-19 06:10:21', '2024-06-20 18:12:34', ROW('7553 Key Deer Path','Michigan','Saginaw','48604','United States','+1 873 034 0024'), 6),
    (3.99, 'Delivered', '2024-04-24 07:23:31', '2024-04-25 19:25:44', ROW('7250 Gaffney Street', 'Laurel', 'Laurel', 'Maryland', '20709', 'United States', '+1 176 091 2911'), 9),
    (6.99, 'Delivered', '2024-06-08 13:25:27', '2024-06-10 01:27:40', ROW('1655 Lintz Lane','California','Sacramento','94207','United States','+1 747 096 0005'), 7),
    (3.99, 'Delivered', '2024-10-22 04:10:54', '2024-10-23 16:13:07', ROW('13116 Cheryl Court','Texas','Houston','77070','United States','+1 932 048 0040'), 5),
    (35.99, 'Delivered', '2024-06-25 22:13:46', '2024-06-27 10:15:59', ROW('8293 Aiken Avenue','Mississippi','Jackson','39296','United States','+1 812 060 0027'), 13),
    (4.79, 'Delivered', '2024-01-05 11:14:09', '2024-01-06 23:16:22', ROW('7553 Key Deer Path','Michigan','Saginaw','48604','United States','+1 873 034 0024'), 6),
    (8.99, 'Delivered', '2024-10-19 11:46:26', '2024-10-20 23:48:39', ROW('5137 Castro Court','Georgia','Norcross','30092','United States','+1 972 021 0035'), 14),
    (49.99, 'Delivered', '2023-12-13 10:38:05', '2023-12-14 22:40:18', ROW('7250 Gaffney Street', 'Laurel', 'Laurel', 'Maryland', '20709', 'United States', '+1 176 091 2911'), 9),
    (79.99, 'Delivered', '2024-06-03 03:58:11', '2024-06-04 16:00:24', ROW('13508 Gough Place','Texas','San Antonio','78215','United States','+1 103 071 0081'), 14),
    (1.89, 'Delivered', '2024-06-06 21:58:59', '2024-06-08 10:01:12', ROW('7250 Gaffney Street', 'Laurel', 'Laurel', 'Maryland', '20709', 'United States', '+1 176 091 2911'), 9),
    (1.99, 'Waiting Payment', '2024-06-13 11:53:09', '2024-06-14 23:55:22', ROW('1655 Lintz Lane','California','Sacramento','94207','United States','+1 747 096 0005'), 7),
    (3.29, 'Delivered', '2023-12-01 13:51:53', '2023-12-03 01:54:06', ROW('6130 Kelley Margaret Place','Indiana','Muncie','47306','United States','+1 010 071 0038'), 7),
    (29.99, 'Delivered', '2023-12-04 13:24:32', '2023-12-06 01:26:45', ROW('7250 Gaffney Street', 'Laurel', 'Laurel', 'Maryland', '20709', 'United States', '+1 176 091 2911'), 9),

INSERT INTO discount (name, percentage, start_date, end_date, promotion_id) VALUES
('Special Week30', 0.3, '2023-12-30T06:01:30+00:00', '2023-12-31T05:08:19+00:00', 2),
('Rapid Sales40', 0.4, '2024-06-10T23:25:08+00:00', '2024-06-14T14:56:35+00:00', 6),
('Rapid Sales50', 0.5, '2024-06-27T23:49:13+00:00', '2024-07-01T22:02:21+00:00', 6),
('Rapid Sales30', 0.3, '2024-07-05T23:23:41+00:00', '2024-07-10T00:45:14+00:00', 6),
('Rapid Sales20', 0.2, '2024-05-09T02:04:24+00:00', '2024-05-12T04:39:31+00:00', 6),
('Special Week40', 0.4, '2023-11-09T11:58:38+00:00', '2023-11-09T15:07:29+00:00', 2),
('Rapid Sales45', 0.45, '2024-06-05T09:14:02+00:00', '2024-06-08T22:33:31+00:00', 6),
('Special Week50', 0.5, '2024-03-03T15:15:49+00:00', '2024-03-05T15:42:25+00:00', 2);

\set file_path :current_dir'/notification.csv'

COPY "notification"("id","title","message")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

INSERT INTO notified (user_id, notification_id) VALUES
(10,16),
(6,4),
(6,12),
(5,4),
(9,1),
(9,13),
(9,14),
(9,13),
(10,16),
(8,18),
(14,10),
(5,29),
(14,21),
(5,9),
(8,1),
(12,28),
(14,29),
(7,12),
(11,1),
(11,10),
(7,9),
(13,23),
(7,30),
(13,21),
(5,28),
(7,21),
(9,8),
(7,12),
(6,19),
(9,24),
(6,20),
(5,8),
(12,21),
(8,12),
(11,25),
(8,18),
(13,27),
(14,7),
(7,26),
(12,24),
(13,1),
(12,12),
(5,8),
(7,13),
(5,8),
(5,12),
(8,4),
(6,13),
(8,5),
(12,1),
(14,21),
(12,23),
(11,11),
(10,15),
(14,20),
(11,11),
(12,26),
(9,28),
(14,8),
(7,23),
(5,30),
(7,25),
(8,23),
(7,2),
(9,21),
(10,8),
(8,1),
(5,9),
(10,1),
(9,11),
(7,5),
(8,11),
(9,23),
(12,28),
(14,15),
(12,22),
(13,19),
(11,16),
(8,29),
(12,9),
(12,6),
(6,6),
(5,19),
(7,22),
(7,13),
(8,9),
(14,29),
(8,8),
(9,2),
(13,7),
(14,18),
(11,11),
(8,7),
(14,3),
(13,13),
(13,2),
(12,30),
(8,16),
(11,21),
(8,10);

INSERT INTO payment_methods (provider, details, user_id) VALUES
('Card', 'Credit Card ending in 1234', 9),
('Card', 'Credit Card ending in 5679', 6),
('PayPal', 'Account: james.c4rter@gmail.com', 9),
('Card', 'Credit Card ending in 4236', 8),
('Card', 'Credit Card ending in 6457', 7),
('Revolut', 'Account: wthewheh@gmail.com', 11),
('Paypal', 'Account: efbewhew@gmail.com', 12),
('Card', 'Credit Card ending in 4596', 14),
('Paypal', 'Account linked to wethehe@gmail.com', 5),
('Card', 'Credit Card ending in 5412', 10);

\set file_path :current_dir'/product.csv'

COPY "product"("id","title","description","images","type","platform","region","price","rating","visibility","discount_id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

\set file_path :current_dir'/product_in_category.csv'

COPY "product_in_category"("product_id","category_id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

\set file_path :current_dir'/product_key.csv'

COPY "product_key"("id","key","order_id","key_receipt","product_id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

INSERT INTO promotion (name, description)
VALUES
    ('Mega Discounts', 'Big savings are just a click away!'),
    ('Special Week', 'The discounts youve been waiting for'),
    ('Action Days', 'Deals that make you double-take!'),
    ('Flash Sales', 'Flash Sale Alert! Prices drop'),
    ('Extra Sales', 'Dont miss out!'),
    ('Rapid Sales', 'Stock up and save big! Limited-time offers');

\set file_path :current_dir'/review.csv'

COPY "review"("id","text","rating","review_date","product_id","user_id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

\set file_path :current_dir'/shopping_cart.csv'

COPY "shopping_cart"("quantity","user_id","product_id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

\set file_path :current_dir'/transaction.csv'

COPY "transaction"("id","date","amount","provider","status","order_id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

\set file_path :current_dir'/users.csv'

COPY "users"("id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');

\set file_path :current_dir'/wishlist.csv'

COPY "wishlist"("user_id","product_id")
FROM :'file_path'
WITH (FORMAT csv, DELIMITER ',', NULL 'NULL', QUOTE '"');
```

## Revision History

Here are the changes made to the different submissions of the document:

1. **Update Schema - User Table**
   *Afonso Machado Neves, (18/11/2024)*
   - Updated the A1 section.

---

GROUP24105, 04/11/2024

* Afonso Neves, up202108884@up.pt (Editor)
* André Pinto, up202108856@up.pt
* Beatriz Oliveira, up202204353@up.pt
* Victor Velasco, up202401431@up.pt
