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

> Transactions needed to assure the integrity of the data.

| **Transaction Name**                   | **Justification**                                                                                                        | **Isolation Level** | **Complete SQL Code** |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------|----------------------|------------------------|
| **Delete User**                        | This transaction removes all records associated with a specific user, ensuring the database maintains referential integrity when a user is deleted. | `SERIALIZABLE`       | See code below.        |

```sql
CREATE OR REPLACE PROCEDURE delete_user(user_to_delete INT)
LANGUAGE plpgsql
AS $$
BEGIN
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

    RAISE NOTICE 'User % was deleted successfully', user_to_delete;

EXCEPTION
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Error occurred while deleting user %: %', user_to_delete, SQLERRM;
END;
$$;
```
| **Transaction Name**                   | **Justification**                                                                                                        | **Isolation Level** | **Complete SQL Code** |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------|----------------------|------------------------|
| **Apply Promotion to All Products**    | This transaction applies any active discount to all eligible products, updating prices based on a specified discount rate. | `READ COMMITTED`     | See code below.        |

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

EXCEPTION
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Error applying promotions: %', SQLERRM;
END;
$$;
```
## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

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
DROP TABLE IF EXISTS administrator CASCADE;
DROP TABLE IF EXISTS authenticated CASCADE;
DROP TABLE IF EXISTS payment_methods CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS transaction CASCADE;
DROP TABLE IF EXISTS promotion CASCADE;
DROP TABLE IF EXISTS discount CASCADE;
DROP TABLE IF EXISTS product CASCADE;
DROP TABLE IF EXISTS product_key CASCADE;
DROP TABLE IF EXISTS category CASCADE;
DROP TABLE IF EXISTS product_in_category CASCADE;
DROP TABLE IF EXISTS shopping_cart CASCADE;
DROP TABLE IF EXISTS wishlist CASCADE;
DROP TABLE IF EXISTS review CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS notified CASCADE;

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
    id SERIAL PRIMARY KEY
);

CREATE TABLE administrator (
    PRIMARY KEY (id),
    first_name VARCHAR(255) NOT NULL,
    last_name VARCHAR(255) NOT NULL,
    username VARCHAR(255) NOT NULL CONSTRAINT admin_username_uk UNIQUE,
    email VARCHAR(255) NOT NULL CONSTRAINT admin_email_uk UNIQUE,
    password VARCHAR(255) NOT NULL,
    CONSTRAINT admin_username_length CHECK (LENGTH(username) >= 5 AND LENGTH(username) <= 20)
) INHERITS (users);

CREATE TABLE authenticated (
    PRIMARY KEY (id),
    first_name VARCHAR(255) NOT NULL,
    last_name VARCHAR(255) NOT NULL,
    username VARCHAR(255) NOT NULL CONSTRAINT auth_username_uk UNIQUE,
    email VARCHAR(255) NOT NULL CONSTRAINT auth_email_uk UNIQUE,
    password VARCHAR(255) NOT NULL,
    profile_picture TEXT NOT NULL DEFAULT 'default.jpg',
    preferred_address address,
    CONSTRAINT auth_username_length CHECK (LENGTH(username) >= 5 AND LENGTH(username) <= 20)
) INHERITS (users);

CREATE TABLE payment_methods (
    id SERIAL PRIMARY KEY,
    provider provider NOT NULL,
    details TEXT NOT NULL,
    user_id INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES authenticated(id) ON DELETE CASCADE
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
    FOREIGN KEY (user_id) REFERENCES authenticated(id) ON DELETE SET DEFAULT
);

CREATE TABLE transaction (
    id SERIAL PRIMARY KEY,
    date TIMESTAMP NOT NULL DEFAULT now(),
    amount DECIMAL(5,2) NOT NULL,
    provider provider NOT NULL,
    status status NOT NULL DEFAULT 'Completed',
    order_id INT NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE
);

CREATE TABLE promotion (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL CONSTRAINT promotion_name_uk UNIQUE,
    description TEXT NOT NULL
);

CREATE TABLE discount (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL CONSTRAINT discount_name_uk UNIQUE,
    percentage DECIMAL(3,2) NOT NULL,
    start_date TIMESTAMP NOT NULL DEFAULT now(),
    end_date TIMESTAMP NOT NULL,
    promotion_id INT,
    CONSTRAINT discount_dates_ck CHECK (end_date > start_date),
    CONSTRAINT discount_percent_ck CHECK (percentage > 0 AND percentage < 1),
    FOREIGN KEY (promotion_id) REFERENCES promotion(id) ON DELETE CASCADE
);

CREATE TABLE product (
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
    FOREIGN KEY (discount_id) REFERENCES discount(id) ON DELETE SET NULL
);

CREATE TABLE product_key (
    id SERIAL PRIMARY KEY,
    key VARCHAR(255) NOT NULL CONSTRAINT product_key_uk UNIQUE,
    receipt TEXT,
    order_id INT,
    product_id INT NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE
);

CREATE TABLE category (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL CONSTRAINT category_name_uk UNIQUE,
    description TEXT NOT NULL
);

CREATE TABLE product_in_category (
    product_id INT NOT NULL,
    category_id INT NOT NULL,
    PRIMARY KEY (product_id, category_id),
    FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES category(id) ON DELETE CASCADE
);

CREATE TABLE shopping_cart_item (
    quantity INT NOT NULL DEFAULT 1,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    PRIMARY KEY (user_id, product_id),
    CONSTRAINT shopping_cart_item_quantity_ck CHECK (quantity >= 1),
    FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES authenticated(id) ON DELETE CASCADE
);

CREATE TABLE wishlist (
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    PRIMARY KEY (user_id, product_id),
    FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES authenticated(id) ON DELETE CASCADE
);

CREATE TABLE review (
    id SERIAL PRIMARY KEY,
    text TEXT NOT NULL,
    rating DECIMAL(3,2) NOT NULL,
    review_date TIMESTAMP NOT NULL DEFAULT now(),
    product_id INT NOT NULL,
    user_id INT NOT NULL DEFAULT 1,
    CONSTRAINT review_duplicated_ck UNIQUE (product_id, user_id),
    CONSTRAINT review_rating_ck CHECK (rating >= 0 AND rating <= 5),
    FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES authenticated(id) ON DELETE SET DEFAULT
);

CREATE TABLE notification (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL
);

CREATE TABLE notified (
    user_id INT NOT NULL,
    notification_id INT NOT NULL,
    PRIMARY KEY (user_id, notification_id),
    FOREIGN KEY (user_id) REFERENCES authenticated(id) ON DELETE CASCADE,
    FOREIGN KEY (notification_id) REFERENCES notification(id) ON DELETE CASCADE
);

-----------------------------------------
-- PERFORMANCE INDEXES
-----------------------------------------

CREATE INDEX orders_idx ON orders USING hash(user_id);

CREATE INDEX product_key_idx ON product_key USING btree(order_id, product_id);

CREATE INDEX transaction_idx ON transaction USING hash(order_id);

-----------------------------------------
-- FULL-TEXT SEARCH INDEX
-----------------------------------------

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
    BEFORE INSERT OR UPDATE
    ON product
    FOR EACH ROW
EXECUTE PROCEDURE product_search_update();

CREATE INDEX product_search_idx ON product USING GIN(tsvectors);

-----------------------------------------
-- TRIGGERS
-----------------------------------------

-- TRIGGER01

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
AFTER INSERT ON transaction
FOR EACH ROW
EXECUTE FUNCTION update_order_status();

-- TRIGGER03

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

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUP24105, 04/11/2024

* Afonso Neves, up202108884@up.pt (Editor)
* André Pinto, up202108856@up.pt
* Beatriz Oliveira, up202204353@up.pt
* Victor Velasco, up202401431@up.pt