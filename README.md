# Ajax_Rest_full
# RESTful API with AJAX - Complete Guide

## What is a RESTful API?

REST (Representational State Transfer) is an architectural style for building web services using standard HTTP methods:
- **GET** - Retrieve data
- **POST** - Create new data
- **PUT** - Update entire resource
- **PATCH** - Partial update
- **DELETE** - Remove data

---

## Step 1: Setup Laravel Project

```bash
composer create-project laravel/laravel restful-api
cd restful-api
```

Configure `.env`:
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=restful_db
DB_USERNAME=root
DB_PASSWORD=
```

---

## Step 2: Create Model, Migration & Seeder

```bash
php artisan make:model Product -m -s
```

Edit `database/migrations/xxxx_xx_xx_create_products_table.php`:
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->text('description');
            $table->decimal('price', 10, 2);
            $table->integer('quantity')->default(0);
            $table->string('category');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('products');
    }
};
```

Edit `app/Models/Product.php`:
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    protected $fillable = ['name', 'description', 'price', 'quantity', 'category'];
    protected $casts = [
        'price' => 'decimal:2',
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
    ];
}
```

Edit `database/seeders/ProductSeeder.php`:
```php
<?php

namespace Database\Seeders;

use App\Models\Product;
use Illuminate\Database\Seeder;

class ProductSeeder extends Seeder
{
    public function run(): void
    {
        Product::create([
            'name' => 'Laptop',
            'description' => 'High-performance laptop for professionals',
            'price' => 1299.99,
            'quantity' => 10,
            'category' => 'Electronics'
        ]);

        Product::create([
            'name' => 'Mouse',
            'description' => 'Wireless ergonomic mouse',
            'price' => 29.99,
            'quantity' => 50,
            'category' => 'Accessories'
        ]);

        Product::create([
            'name' => 'Keyboard',
            'description' => 'Mechanical gaming keyboard',
            'price' => 99.99,
            'quantity' => 25,
            'category' => 'Accessories'
        ]);

        Product::create([
            'name' => 'Monitor',
            'description' => '4K Ultra HD Monitor',
            'price' => 499.99,
            'quantity' => 15,
            'category' => 'Electronics'
        ]);
    }
}
```

Run migrations:
```bash
php artisan migrate --seed
```

---

## Step 3: Create RESTful Controller

```bash
php artisan make:controller Api/ProductController --api --model=Product
```

Edit `app/Http/Controllers/Api/ProductController.php`:
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Product;
use Illuminate\Http\Request;

class ProductController extends Controller
{
    // GET - List all products with pagination
    public function index()
    {
        try {
            $products = Product::paginate(10);
            
            return response()->json([
                'success' => true,
                'message' => 'Products retrieved successfully',
                'data' => $products
            ], 200);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error retrieving products',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    // POST - Create new product
    public function store(Request $request)
    {
        try {
            $validated = $request->validate([
                'name' => 'required|string|max:255|unique:products',
                'description' => 'required|string',
                'price' => 'required|numeric|min:0',
                'quantity' => 'required|integer|min:0',
                'category' => 'required|string|max:100'
            ]);

            $product = Product::create($validated);

            return response()->json([
                'success' => true,
                'message' => 'Product created successfully',
                'data' => $product
            ], 201);
        } catch (\Illuminate\Validation\ValidationException $e) {
            return response()->json([
                'success' => false,
                'message' => 'Validation failed',
                'errors' => $e->errors()
            ], 422);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error creating product',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    // GET - Show single product
    public function show(Product $product)
    {
        try {
            return response()->json([
                'success' => true,
                'message' => 'Product retrieved successfully',
                'data' => $product
            ], 200);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error retrieving product',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    // PUT/PATCH - Update product
    public function update(Request $request, Product $product)
    {
        try {
            $validated = $request->validate([
                'name' => 'required|string|max:255|unique:products,name,' . $product->id,
                'description' => 'required|string',
                'price' => 'required|numeric|min:0',
                'quantity' => 'required|integer|min:0',
                'category' => 'required|string|max:100'
            ]);

            $product->update($validated);

            return response()->json([
                'success' => true,
                'message' => 'Product updated successfully',
                'data' => $product
            ], 200);
        } catch (\Illuminate\Validation\ValidationException $e) {
            return response()->json([
                'success' => false,
                'message' => 'Validation failed',
                'errors' => $e->errors()
            ], 422);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error updating product',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    // DELETE - Remove product
    public function destroy(Product $product)
    {
        try {
            $product->delete();

            return response()->json([
                'success' => true,
                'message' => 'Product deleted successfully'
            ], 200);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error deleting product',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    // GET - Search products
    public function search(Request $request)
    {
        try {
            $query = $request->input('q');
            
            if (!$query) {
                return response()->json([
                    'success' => false,
                    'message' => 'Search query required'
                ], 400);
            }

            $products = Product::where('name', 'LIKE', "%{$query}%")
                ->orWhere('description', 'LIKE', "%{$query}%")
                ->orWhere('category', 'LIKE', "%{$query}%")
                ->paginate(10);

            return response()->json([
                'success' => true,
                'message' => 'Search results',
                'data' => $products
            ], 200);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error searching products',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    // GET - Filter by category
    public function filterByCategory($category)
    {
        try {
            $products = Product::where('category', $category)->paginate(10);

            return response()->json([
                'success' => true,
                'message' => 'Products retrieved successfully',
                'data' => $products
            ], 200);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error retrieving products',
                'error' => $e->getMessage()
            ], 500);
        }
    }
}
```

---

## Step 4: Setup API Routes

Edit `routes/api.php`:
```php
<?php

use App\Http\Controllers\Api\ProductController;
use Illuminate\Support\Facades\Route;

// RESTful API Routes
Route::apiResource('products', ProductController::class);

// Additional routes
Route::get('products/search', [ProductController::class, 'search']);
Route::get('products/category/{category}', [ProductController::class, 'filterByCategory']);

// API version prefix (optional)
Route::prefix('v1')->group(function () {
    Route::apiResource('products', ProductController::class);
});
```

---

## Step 5: Create Frontend View

Create `resources/views/api-test.blade.php`:
```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RESTful API with AJAX</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        h1 {
            color: white;
            text-align: center;
            margin-bottom: 30px;
        }

        .controls {
            background: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            align-items: center;
        }

        input[type="text"], input[type="number"], select {
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
        }

        button {
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }

        .btn-primary {
            background: #667eea;
            color: white;
        }

        .btn-primary:hover {
            background: #5568d3;
        }

        .btn-secondary {
            background: #6c757d;
            color: white;
        }

        .btn-success {
            background: #28a745;
            color: white;
        }

        .btn-danger {
            background: #dc3545;
            color: white;
        }

        .btn-info {
            background: #17a2b8;
            color: white;
        }

        .alert {
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
            display: none;
            animation: slideDown 0.3s ease-out;
        }

        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .alert-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .alert.show {
            display: block;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
        }

        .product-card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }

        .product-card h3 {
            color: #333;
            margin-bottom: 10px;
            font-size: 18px;
        }

        .product-card p {
            color: #666;
            font-size: 13px;
            margin-bottom: 10px;
            line-height: 1.5;
        }

        .product-info {
            background: #f5f5f5;
            padding: 10px;
            border-radius: 5px;
            margin: 10px 0;
            font-size: 13px;
        }

        .product-info strong {
            color: #667eea;
        }

        .product-actions {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        .product-actions button {
            flex: 1;
            padding: 8px;
            font-size: 12px;
        }

        .loading {
            text-align: center;
            padding: 40px;
            color: white;
            font-size: 16px;
        }

        .no-products {
            text-align: center;
            padding: 60px 20px;
            color: white;
            font-size: 18px;
        }

        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
        }

        .modal-content {
            background-color: white;
            margin: 5% auto;
            padding: 30px;
            border-radius: 10px;
            width: 90%;
            max-width: 500px;
            animation: slideIn 0.3s ease-out;
        }

        @keyframes slideIn {
            from {
                transform: translateY(-50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .modal-header {
            font-size: 20px;
            margin-bottom: 20px;
            color: #333;
        }

        .modal-close {
            float: right;
            font-size: 24px;
            cursor: pointer;
            color: #999;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            color: #333;
            font-weight: 600;
        }

        .form-group input, .form-group textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
        }

        .form-group textarea {
            resize: vertical;
            min-height: 100px;
        }

        .pagination {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 30px;
        }

        .pagination button {
            padding: 8px 15px;
        }

        .pagination button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .spinner {
            display: inline-block;
            width: 12px;
            height: 12px;
            background: currentColor;
            border-radius: 100%;
            animation: spin 1s infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🛒 RESTful API Product Manager</h1>

        <div id="alert" class="alert"></div>

        <!-- Controls Section -->
        <div class="controls">
            <input type="text" id="searchInput" placeholder="Search products...">
            <button class="btn-primary" onclick="handleSearch()">🔍 Search</button>
            
            <select id="categoryFilter">
                <option value="">All Categories</option>
                <option value="Electronics">Electronics</option>
                <option value="Accessories">Accessories</option>
                <option value="Software">Software</option>
            </select>
            <button class="btn-info" onclick="handleFilter()">Filter</button>
            
            <button class="btn-success" onclick="openCreateModal()">➕ Add Product</button>
            <button class="btn-secondary" onclick="loadProducts()">🔄 Refresh</button>
        </div>

        <!-- Products Grid -->
        <div class="products-grid" id="productsContainer">
            <div class="loading">Loading products...</div>
        </div>

        <!-- Pagination -->
        <div class="pagination" id="pagination"></div>
    </div>

    <!-- Create/Edit Modal -->
    <div id="productModal" class="modal">
        <div class="modal-content">
            <span class="modal-close" onclick="closeModal()">&times;</span>
            <div class="modal-header">
                <span id="modalTitle">Add Product</span>
            </div>

            <form id="productForm" onsubmit="handleSubmit(event)">
                <div class="form-group">
                    <label for="name">Product Name</label>
                    <input type="text" id="name" required>
                </div>

                <div class="form-group">
                    <label for="description">Description</label>
                    <textarea id="description" required></textarea>
                </div>

                <div class="form-group">
                    <label for="price">Price</label>
                    <input type="number" id="price" step="0.01" min="0" required>
                </div>

                <div class="form-group">
                    <label for="quantity">Quantity</label>
                    <input type="number" id="quantity" min="0" required>
                </div>

                <div class="form-group">
                    <label for="category">Category</label>
                    <input type="text" id="category" required>
                </div>

                <div style="display: flex; gap: 10px;">
                    <button type="submit" class="btn-success" style="flex: 1;">Save</button>
                    <button type="button" class="btn-secondary" onclick="closeModal()" style="flex: 1;">Cancel</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        const API_URL = '/api/products';
        let currentPage = 1;
        let editingProductId = null;

        // Load all products
        function loadProducts(page = 1) {
            currentPage = page;
            
            fetch(`${API_URL}?page=${page}`)
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        displayProducts(data.data.data);
                        displayPagination(data.data);
                    } else {
                        showAlert('Error loading products', 'error');
                    }
                })
                .catch(error => {
                    console.error('Error:', error);
                    showAlert('Error loading products', 'error');
                });
        }

        // Display products
        function displayProducts(products) {
            const container = document.getElementById('productsContainer');
            
            if (products.length === 0) {
                container.innerHTML = '<div class="no-products">No products found</div>';
                return;
            }

            container.innerHTML = products.map(product => `
                <div class="product-card">
                    <h3>${escapeHtml(product.name)}</h3>
                    <p>${escapeHtml(product.description.substring(0, 80))}...</p>
                    
                    <div class="product-info">
                        <strong>Price:</strong> $${parseFloat(product.price).toFixed(2)}
                    </div>
                    
                    <div class="product-info">
                        <strong>Quantity:</strong> ${product.quantity} units
                    </div>
                    
                    <div class="product-info">
                        <strong>Category:</strong> ${escapeHtml(product.category)}
                    </div>

                    <div class="product-actions">
                        <button class="btn-info" onclick="editProduct(${product.id})">Edit</button>
                        <button class="btn-danger" onclick="deleteProduct(${product.id})">Delete</button>
                    </div>
                </div>
            `).join('');
        }

        // Display pagination
        function displayPagination(data) {
            const pagination = document.getElementById('pagination');
            
            if (data.last_page <= 1) {
                pagination.innerHTML = '';
                return;
            }

            let html = '';

            if (data.current_page > 1) {
                html += `<button class="btn-secondary" onclick="loadProducts(${data.current_page - 1})">Previous</button>`;
            }

            for (let i = 1; i <= data.last_page; i++) {
                if (i === data.current_page) {
                    html += `<button class="btn-primary" style="opacity: 0.7;">${i}</button>`;
                } else {
                    html += `<button class="btn-secondary" onclick="loadProducts(${i})">${i}</button>`;
                }
            }

            if (data.current_page < data.last_page) {
                html += `<button class="btn-secondary" onclick="loadProducts(${data.current_page + 1})">Next</button>`;
            }

            pagination.innerHTML = html;
        }

        // Open create modal
        function openCreateModal() {
            editingProductId = null;
            document.getElementById('modalTitle').textContent = 'Add Product';
            document.getElementById('productForm').reset();
            document.getElementById('productModal').style.display = 'block';
        }

        // Close modal
        function closeModal() {
            document.getElementById('productModal').style.display = 'none';
        }

        // Edit product
        function editProduct(id) {
            fetch(`${API_URL}/${id}`)
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        const product = data.data;
                        document.getElementById('modalTitle').textContent = 'Edit Product';
                        document.getElementById('name').value = product.name;
                        document.getElementById('description').value = product.description;
                        document.getElementById('price').value = product.price;
                        document.getElementById('quantity').value = product.quantity;
                        document.getElementById('category').value = product.category;
                        editingProductId = product.id;
                        document.getElementById('productModal').style.display = 'block';
                    }
                })
                .catch(error => showAlert('Error loading product', 'error'));
        }

        // Handle form submission
        function handleSubmit(event) {
            event.preventDefault();

            const formData = {
                name: document.getElementById('name').value,
                description: document.getElementById('description').value,
                price: parseFloat(document.getElementById('price').value),
                quantity: parseInt(document.getElementById('quantity').value),
                category: document.getElementById('category').value
            };

            const method = editingProductId ? 'PUT' : 'POST';
            const url = editingProductId ? `${API_URL}/${editingProductId}` : API_URL;

            fetch(url, {
                method: method,
                headers: {
                    'Content-Type': 'application/json',
                    'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]')?.content || ''
                },
                body: JSON.stringify(formData)
            })
            .then(response => response.json())
            .then(data => {
                if (data.success) {
                    showAlert(data.message, 'success');
                    closeModal();
                    loadProducts(currentPage);
                } else {
                    showAlert(data.message || 'Error saving product', 'error');
                }
            })
            .catch(error => {
                console.error('Error:', error);
                showAlert('Error saving product', 'error');
            });
        }

        // Delete product
        function deleteProduct(id) {
            if (confirm('Are you sure you want to delete this product?')) {
                fetch(`${API_URL}/${id}`, {
                    method: 'DELETE',
                    headers: {
                        'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]')?.content || ''
                    }
                })
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        showAlert(data.message, 'success');
                        loadProducts(currentPage);
                    } else {
                        showAlert(data.message, 'error');
                    }
                })
                .catch(error => showAlert('Error deleting product', 'error'));
            }
        }

        // Handle search
        function handleSearch() {
            const query = document.getElementById('searchInput').value;
            if (!query) {
                loadProducts();
                return;
            }

            fetch(`${API_URL}/search?q=${encodeURIComponent(query)}`)
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        displayProducts(data.data.data);
                        displayPagination(data.data);
                    }
                })
                .catch(error => showAlert('Error searching products', 'error'));
        }

        // Handle filter
        function handleFilter() {
            const category = document.getElementById('categoryFilter').value;
            if (!category) {
                loadProducts();
                return;
            }

            fetch(`${API_URL}/category/${encodeURIComponent(category)}`)
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        displayProducts(data.data.data);
                        displayPagination(data.data);
                    }
                })
                .catch(error => showAlert('Error filtering products', 'error'));
        }

        // Show alert
        function showAlert(message, type) {
            const alert = document.getElementById('alert');
            alert.textContent = message;
            alert.className = `alert alert-${type} show`;
            setTimeout(() => alert.classList.remove('show'), 4000);
        }

        // Escape HTML
        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // Close modal on outside click
        window.onclick = function(event) {
            const modal = document.getElementById('productModal');
            if (event.target == modal) {
                modal.style.display = 'none';
            }
        }

        // Load products on page load
        loadProducts();
    </script>
</body>
</html>
```

---

## Step 6: Add Route to View

Edit `routes/web.php`:
```php
<?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('api-test');
});
```

---

## Step 7: Run Application

```bash
php artisan serve
```

Visit `http://localhost:8000` in your browser.

---

## REST API Endpoints

| Method | Endpoint | Action |
|--------|----------|--------|
| GET | `/api/products` | Get all products (paginated) |
| POST | `/api/products` | Create new product |
| GET | `/api/products/{id}` | Get single product |
| PUT | `/api/products/{id}` | Update product |
| DELETE | `/api/products/{id}` | Delete product |
| GET | `/api/products/search?q={query}` | Search products |
| GET | `/api/products/category/{category}` | Filter by category |

---

## Key Features

✅ Full RESTful API implementation <br />
✅ CRUD operations with proper HTTP methods<br />
✅ Pagination support<br />
✅ Search functionality<br />
✅ Filter by category<br />
✅ Error handling and validation<br />
✅ AJAX with fetch API<br />
✅ Modal for create/edit<br />
✅ Responsive grid layout<br />
✅ Success/error notifications<br />
✅ XSS protection<br />
✅ Clean JSON responses<br />

---

## HTTP Status Codes

- **200 OK** - Successful GET, PUT, PATCH
- **201 Created** - Successful POST
- **400 Bad Request** - Invalid search query
- **422 Unprocessable Entity** - Validation failed
- **404 Not Found** - Resource not found
- **500 Internal Server Error** - Server error
