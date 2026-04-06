Backend Engineering Intern Case Study – Sanket Ghayal

---

PART 1: Code Review & Debugging

1. Issues Identified

Input validation is missing, so the API may crash if required fields are not provided.

SKU uniqueness is not checked, which can lead to duplicate product entries.

Two separate database commits are used, which can cause partial data issues (product created but inventory not created).

There is no error handling, so failures may crash the system.

Price is not properly validated (should be handled as a decimal/float value).

Product is directly linked to a single warehouse, which does not support multi-warehouse scenarios.



---

2. Impact

Duplicate SKU can cause data inconsistency in the system.

Missing input fields may result in runtime errors.

Multiple commits can lead to inconsistent database state.

Lack of error handling leads to poor user experience.

Incorrect price handling may cause financial inaccuracies.



---

3. Fixed Code

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json

    # Validate required fields
    if not data.get('name') or not data.get('sku'):
        return {"error": "Missing required fields"}, 400

    try:
        # Ensure SKU is unique
        existing = Product.query.filter_by(sku=data['sku']).first()
        if existing:
            return {"error": "SKU already exists"}, 400

        # Create product
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=float(data['price']),
            warehouse_id=data['warehouse_id']
        )

        db.session.add(product)

        # Create inventory record
        inventory = Inventory(
            product=product,
            warehouse_id=data['warehouse_id'],
            quantity=data.get('initial_quantity', 0)
        )

        db.session.add(inventory)

        db.session.commit()

        return {"message": "Product created", "product_id": product.id}

    except Exception as e:
        db.session.rollback()
        return {"error": str(e)}, 500


---

PART 2: Database Design

1. Schema Design

Company(id, name)

Warehouse(id, name, company_id)

Product(id, name, sku UNIQUE, price)

Inventory(id, product_id, warehouse_id, quantity)

Supplier(id, name, email)

Product_Supplier(product_id, supplier_id)

This schema is designed to support multiple warehouses and suppliers efficiently while maintaining data consistency.


---

2. Missing Requirements (Questions)

Can a product have multiple suppliers?

How is sales activity tracked in the system?

What defines the low stock threshold?

How are bundle products structured and stored?



---

3. Design Decisions

SKU is marked as UNIQUE to avoid duplication.

Foreign keys are used to maintain relationships between tables.

Indexing on product_id improves query performance.

Separate Inventory table allows tracking stock across multiple warehouses.



---

PART 3: API Implementation

Endpoint

GET /api/companies/{company_id}/alerts/low-stock


---

Implementation

@app.route('/api/companies/<int:company_id>/alerts/low-stock')
def low_stock(company_id):
    alerts = []

    products = Product.query.all()

    for product in products:
        inventory_list = Inventory.query.filter_by(product_id=product.id).all()

        for inv in inventory_list:
            if inv.quantity < 20:  # assumed threshold
                alerts.append({
                    "product_id": product.id,
                    "product_name": product.name,
                    "sku": product.sku,
                    "warehouse_id": inv.warehouse_id,
                    "current_stock": inv.quantity
                })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }


---

Edge Cases

No products found for the company.

Invalid company ID provided.

Inventory records missing.

Stock value is zero or negative.



---

Approach Explanation

First, all products are fetched.

Then inventory is checked for each warehouse.

If stock is below threshold, it is added to alerts.

Finally, all alerts are returned.


This API helps companies track low stock items and take action quickly.


---

Assumptions

A fixed threshold value (20) is used for simplicity.

Sales activity tracking is not implemented.

Each product is assumed to have at least one supplier.

Assumptions are made due to incomplete requirements.



---

Conclusion

This solution focuses on clean design, basic validation, and simple logic implementation. It ensures data consistency and provides a scalable approach for handling inventory systems.
