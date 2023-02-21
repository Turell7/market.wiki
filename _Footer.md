Developers : [Nick Surin](https://github.com/Turell7), [Denis Gabets](https://github.com/gigabyte1511)
# API project "Market"
## Client Side API.
GET /api/v0.1/client/products - get all products
GET /api/v0.1/client/products/:id - getting a product by ID
GET /api/v0.1/client/category - get all categories
GET /api/v0.1/client/productsWithCategories - get all products divided into categories

## Admin side API.
GET /api/v0.1/admin/products - получение всех продуктов
GET /api/v0.1/admin/products/:id -получение всех продуктов по ID
POST /api/v0.1/admin/products - создание нового продукта
DELETE /api/v0.1/admin/products/:id - удаление продукта по ID
PATCH /api/v0.1/admin/products/:id - редактирование продукта по ID
GET /api/v0.1/admin/signUp - регистрация
GET /api/v0.1/admin/signIn - вход в систему
GET /api/v0.1/admin/signOut - выход из системы
GET /api/v0.1/admin/category - получить все категории
GET /api/v0.1/admin/productsWithCategories - получить продукты с разделением на категории
POST /api/v0.1/admin/category - создать новую категорию


