# Building Your First Serverless API

## Deploying to AWS

1. Initialize the project
    ```bash
    mkdir product-api && cd product-api
    cdk init app --language python

    # Activate the project's virtual environment
    source .venv/bin/activate                 # macOS/Linux
    # .venv\Scripts\Activate.ps1             # Windows PowerShell

    pip install -r requirements.txt
    ```
2. Create Lambda code folder and utilities module
    ```bash
    mkdir lambda_code
    ```
    lambda_code/catalog.py
    ```python
    """Shared data access and response utilities for the product API.

    This is the in-memory catalog used throughout this course. You replace it
    with Amazon DynamoDB in the data module of this learning plan.
    """
    import json

    PRODUCTS = {
        "prod_001": {"id": "prod_001", "name": "Wireless Headphones", "price": 199.99, "category": "Electronics"},
        "prod_002": {"id": "prod_002", "name": "USB-C Cable", "price": 12.99, "category": "Electronics"},
        "prod_003": {"id": "prod_003", "name": "Ceramic Mug", "price": 8.49, "category": "Home Goods"},
    }


    def create_response(status_code, body):
        return {
            "statusCode": status_code,
            "headers": {
                "Content-Type": "application/json",
                "Access-Control-Allow-Origin": "*",
                "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
                "Access-Control-Allow-Headers": "Content-Type, Authorization"
            },
            "body": json.dumps(body) if body else ""
        }


    def get_product(product_id):
        # Returns product from catalog
        return PRODUCTS.get(product_id)


    def get_all_products():
        # Returns all products in store
        return list(PRODUCTS.values())


    def get_products_by_category(category):
        # Returns products matching category (Electronics, Home Goods, etc.)
        return [p for p in PRODUCTS.values() if p["category"].lower() == category.lower()]
    ```

3. Create the five Lambda handler files in lambda_code/

    lambda_code/get_product.py
    ```python
    from catalog import create_response, get_product


    def handler(event, context):
        try:
            product_id = (event.get("pathParameters") or {}).get("id")

            if not product_id:
                return create_response(400, {"error": "Product ID required"})

            product = get_product(product_id)
            if not product:
                return create_response(404, {"error": "Product not found"})

            return create_response(200, product)

        except Exception as e:
            print(f"Error: {str(e)}")  # Log for debugging
            return create_response(500, {"error": "Internal server error"})
    ```

    lambda_code/query_products.py
    ```python
    from catalog import create_response, get_all_products, get_products_by_category


    def handler(event, context):
        try:
            query_params = event.get("queryStringParameters") or {}
            category = query_params.get("category")

            if category:
                products = get_products_by_category(category)
            else:
                products = get_all_products()

            return create_response(200, products)

        except Exception as e:
            print(f"Error: {str(e)}")  # Log for debugging
            return create_response(500, {"error": "Internal server error"})
    ```

    lambda_code/insert_product.py
    ```python
    from catalog import create_response


    def handler(event, context):
        # Product creation requires persistent storage. You implement this
        # with Amazon DynamoDB in the data module of this learning plan.
        return create_response(501, {
            "error": "NotImplementedError",
            "message": "POST /products is implemented in the data module of this learning plan"
        })
    ```

    lambda_code/update_product.py
    ```python
    from catalog import create_response


    def handler(event, context):
        # Product updates require persistent storage. You implement this
        # with Amazon DynamoDB in the data module of this learning plan.
        return create_response(501, {
            "error": "NotImplementedError",
            "message": "PUT /products/{id} is implemented in the data module of this learning plan"
        })
    ```

    lambda_code/options.py
    ```python
    def handler(event, context):
        return {
            "statusCode": 200,
            "headers": {
                "Access-Control-Allow-Origin": "*",
                "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
                "Access-Control-Allow-Headers": "Content-Type, Authorization"
            },
            "body": ""
        }
    ```

4. Replace the stack definition.

    product_api/product_api_stack.py
    ```python
    from aws_cdk import CfnOutput, Stack, aws_lambda, aws_apigateway as apigw

    class ProductApiStack(Stack):
        def __init__(self, scope, construct_id, **kwargs):
            super().__init__(scope, construct_id, **kwargs)

            # Create Lambda functions pointing to your handler code
            self.get_product = aws_lambda.Function(
                self, "GetProduct",
                runtime=aws_lambda.Runtime.PYTHON_3_13,
                handler="get_product.handler",
                code=aws_lambda.Code.from_asset("lambda_code")
            )

            self.query_products = aws_lambda.Function(
                self, "QueryProducts",
                runtime=aws_lambda.Runtime.PYTHON_3_13,
                handler="query_products.handler",
                code=aws_lambda.Code.from_asset("lambda_code")
            )

            self.insert_product = aws_lambda.Function(
                self, "InsertProduct",
                runtime=aws_lambda.Runtime.PYTHON_3_13,
                handler="insert_product.handler",
                code=aws_lambda.Code.from_asset("lambda_code")
            )

            self.update_product = aws_lambda.Function(
                self, "UpdateProduct",
                runtime=aws_lambda.Runtime.PYTHON_3_13,
                handler="update_product.handler",
                code=aws_lambda.Code.from_asset("lambda_code")
            )

            self.options = aws_lambda.Function(
                self, "Options",
                runtime=aws_lambda.Runtime.PYTHON_3_13,
                handler="options.handler",
                code=aws_lambda.Code.from_asset("lambda_code")
            )

            # Create API Gateway and wire it to Lambda
            api = apigw.RestApi(
                self, "ProductsAPI",
                deploy_options=apigw.StageOptions(stage_name="dev")
            )

            products = api.root.add_resource("products")
            products.add_method("GET", apigw.LambdaIntegration(self.query_products))
            products.add_method("POST", apigw.LambdaIntegration(self.insert_product))
            products.add_method("OPTIONS", apigw.LambdaIntegration(self.options))

            product_by_id = products.add_resource("{id}")
            product_by_id.add_method("GET", apigw.LambdaIntegration(self.get_product))
            product_by_id.add_method("PUT", apigw.LambdaIntegration(self.update_product))
            product_by_id.add_method("OPTIONS", apigw.LambdaIntegration(self.options))

            # Print the API endpoint after deployment
            CfnOutput(self, "ProductsApiUrl", value=api.url)
    ```

5. Bootstrap AWS CDK (first time only)
    ```bash
    # Navigate to project directory
    cd product-api

    # Bootstrap AWS CDK, naming the account and Region explicitly
    cdk bootstrap aws://ACCOUNT-NUMBER/REGION

    # For example:
    #   cdk bootstrap aws://123456789012/us-east-1

    # Expected output:
    #   Bootstrapping environment aws://123456789012/us-east-1...
    #   Environment aws://123456789012/us-east-1 bootstrapped.
    ```

6. Deploy your API stack
    ```bash
    # Deploy the stack
    cdk deploy ProductApiStack

    # CDK will display:
    # - Resources to be created/updated/deleted
    # - IAM policy changes (if any)
    # - Estimated costs (if significant)

    # Type 'y' to confirm deployment
    ```

7. Save your API endpoint
    ```bash
    # Copy the ProductsApiUrl from the output above
    API_URL="copy_from_above_output"
    ```

## Testing your deployed API

```bash
# Replace with your actual API URL from deployment output
API_URL="https://<api-id>.execute-api.<region>.amazonaws.com/dev"

# Test 1: List all products (should work)
curl "$API_URL/products"

# Test 2: Get specific product (should work)
curl "$API_URL/products/prod_001"

# Test 3: Filter by category (should work)
curl "$API_URL/products?category=Electronics"

# Test 4: CORS preflight (should work)
curl -X OPTIONS "$API_URL/products" -v

# Test 5: Create product (returns NotImplementedError)
curl -X POST "$API_URL/products" \
  -H "Content-Type: application/json" \
  -d '{"name": "New Product", "price": 99.99}'

# Test 6: Update product (returns NotImplementedError)
curl -X PUT "$API_URL/products/prod_001" \
  -H "Content-Type: application/json" \
  -d '{"name": "Updated Product", "price": 149.99}'
```

Clean up when finished:
```bash
# Remove all deployed resources
cdk destroy ProductApiStack

# Confirm deletion when prompted
```