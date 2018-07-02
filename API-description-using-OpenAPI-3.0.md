```
openapi: "3.0.0"
info:
  title: k4ever API
  version: 1.0.0
  license:
    name: AGPL+
servers:
  - url: http://k4ever.freitagsrunde/api/v1
paths:
  /users/:
    get:
      summary: list of all user accounts present on the system
      operationId: listUsers
      tags:
        - users
      parameters:
        - name: limit
          in: query
          description: How many items to return at one time (max 100)
          required: false
          schema:
            type: integer
            format: int32
      responses:
        '200':
          description: A paged array of users
          headers:
            x-next:
              description: A link to the next page of responses
              schema:
                type: string
          content:
            application/json:    
              schema:
                $ref: "#/components/schemas/Users"
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
    post:
      summary: Create a user
      operationId: createUsers
      tags:
        - users
      responses:
        '201':
          description: Null response
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
  /user/{userId}:
    get:
      summary: Info for a specific user
      operationId: showUserById
      tags:
        - users
      parameters:
        - name: userId
          in: path
          required: true
          description: The id of the user to retrieve
          schema:
            type: string
      responses:
        '200':
          description: Expected response to a valid request
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
                
  /user/{userId}/balance_history/:
    get:
      summary: list of balance history items for the specified user
      operationId: showBalanceHistoryByUserId
      tags:
        - users
      parameters:
        - name: userId
          in: path
          required: true
          description: The id of the user to retrieve history items for
          schema:
            type: string
        - name: limit
          in: query
          description: How many items to return at one time (max 100)
          required: false
          schema:
            type: integer
            format: int32
      responses:
        '200':
          description: A paged array of balance history items
          headers:
            x-next:
              description: A link to the next page of responses
              schema:
                type: string
          content:
            application/json:    
              schema:
                $ref: "#/components/schemas/BalanceHistoryItems"
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
                
  /user/{userId}/purchase_history/:
    get:
      summary: list of purchase history items for the specified user
      operationId: showPurchaseHistoryByUserId
      tags:
        - users
      parameters:
        - name: userId
          in: path
          required: true
          description: The id of the user to retrieve history items for
          schema:
            type: string
        - name: limit
          in: query
          description: How many items to return at one time (max 100)
          required: false
          schema:
            type: integer
            format: int32
      responses:
        '200':
          description: A paged array of purchase history items
          headers:
            x-next:
              description: A link to the next page of responses
              schema:
                type: string
          content:
            application/json:    
              schema:
                $ref: "#/components/schemas/PurchaseHistoryItems"
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
                
  /products/:
    get:
      summary:  list of all products
      operationId: listProducts
      tags:
        - products
      parameters:
        - name: limit
          in: query
          description: How many items to return at one time (max 100)
          required: false
          schema:
            type: integer
            format: int32
      responses:
        '200':
          description: A paged array of products
          headers:
            x-next:
              description: A link to the next page of responses
              schema:
                type: string
          content:
            application/json:    
              schema:
                $ref: '#/components/schemas/Products'
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
  /product/{productId}:
    get:
      summary: Info for a specific product
      operationId: showProductById
      tags:
        - products
      parameters:
        - name: productId
          in: path
          required: true
          description: The id of the product to retrieve
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: Expected response to a valid request
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Product"
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
components:
  schemas:
    User:
      required:
        - id
        - user_name
        - display_name
      properties:
        id:
          type: integer
          format: int64
        user_name:
          type: string
        display_name:
          type: string
          
    Users:
      type: array
      items:
        $ref: "#/components/schemas/User"
        
        
    BalanceHistoryItem:
      required:
        - id
        - amount
        - date
      properties:
        id:
          type: integer
          format: int64
        amount: 
          type: number
          format: double
        date:
          type: string
          format: date
          
    BalanceHistoryItems:
      type: array
      items:
        $ref: "#/components/schemas/BalanceHistoryItem"
        
        
    PurchaseHistoryItem:
      required:
        - id
        - products
        - date
      properties:
        id:
          type: integer
          format: int64
        products: 
          type: array
          items:
            $ref: "#/components/schemas/Product"
        date:
          type: string
          format: date
        
    PurchaseHistoryItems:
      type: array
      items:
        $ref: "#/components/schemas/PurchaseHistoryItem"
        
        
    Product:
      required:
        - id
        - name
        - description
        - price
        - deposit
        - barcode
        - typeid
        - archived
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
        description:
          type: string
        price:
          type: number
          format: double
        deposit:
          type: number
          format: double
        barcode:
          type: integer
          format: int64
        typeid:
          type: array
          items:
            type: integer
        archived:
          type: boolean
            
    Products:
      type: array
      items:
        $ref: "#/components/schemas/Product"
        
        
    Error:
      required:
        - code
        - message
      properties:
        code:
          type: integer
          format: int32
        message:
          type: string
```