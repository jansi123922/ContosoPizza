# 🍕 ContosoPizza

\<h2>📌 Project Overview\</h2>

ContosoPizza is an ASP.NET Core Web API project developed using C#. It demonstrates RESTful API development and CRUD (Create, Read, Update, Delete) operations for managing pizza records. It also includes a Weather Forecast API that generates sample weather information.

\<h2>🛠️ Technologies Used\</h2>

- C#
- ASP.NET Core Web API
- .NET
- LINQ
- RESTful APIs

\<h2>📂 Project Structure\</h2>

```text
ContosoPizza/
│
├── Controllers/
│   ├── PizzaController.cs
│   └── WeatherForecastController.cs
│
├── Models/
│   └── Pizza.cs
│
├── Services/
│   └── PizzaService.cs
│
├── ContosoPizza.csproj
├── ContosoPizza.http
├── WeatherForecast.cs
├── appsettings.json
└── appsettings.Development.json
```

\<h2>✨ Features\</h2>

\<h3>1. Pizza Management (CRUD Operations)\</h3>

- Retrieve all pizzas.
- Retrieve a pizza by its ID.
- Add a new pizza.
- Update an existing pizza.
- Delete a pizza.
- Handle invalid requests and missing records.

\<h3>2. Pizza Model\</h3>

The Pizza model contains the following properties:

\<table>   \<tr>     \<th>Property\</th>     \<th>Data Type\</th>     \<th>Description\</th>   \</tr>   \<tr>     \<td>Id\</td>     \<td>int\</td>     \<td>Unique pizza identifier\</td>   \</tr>   \<tr>     \<td>Name\</td>     \<td>string?\</td>     \<td>Name of the pizza\</td>   \</tr>   \<tr>     \<td>IsGlutenFree\</td>     \<td>bool\</td>     \<td>Indicates whether the pizza is gluten-free\</td>   \</tr> \</table>

\<h3>3. Pizza Service\</h3>

PizzaService manages pizza records using an in-memory List.

- Initializes two sample pizza records.
- Retrieves all pizza records.
- Finds pizzas using LINQ.
- Adds new pizzas with automatically generated IDs.
- Updates existing pizza records.
- Deletes pizza records.

**Initial Sample Data:**

| ID | Name            | Is Gluten Free |
| -- | --------------- | -------------- |
| 1  | Classic Italian | No             |
| 2  | Veggie          | Yes            |

\<h3>4. Weather Forecast API\</h3>

- Generates weather forecasts for five upcoming days.
- Displays forecast dates.
- Generates random temperatures.
- Provides random weather summaries.

\<h2>🌐 API Endpoints\</h2>

\<h3>PizzaController\</h3>

Base Route: `/Pizza`

\<table>   \<tr>     \<th>HTTP Method\</th>     \<th>Endpoint\</th>     \<th>Description\</th>   \</tr>   \<tr>     \<td>GET\</td>     \<td>/Pizza\</td>     \<td>Retrieve all pizzas\</td>   \</tr>   \<tr>     \<td>GET\</td>     \<td>/Pizza/{id}\</td>     \<td>Retrieve pizza by ID\</td>   \</tr>   \<tr>     \<td>POST\</td>     \<td>/Pizza\</td>     \<td>Create a new pizza\</td>   \</tr>   \<tr>     \<td>PUT\</td>     \<td>/Pizza/{id}\</td>     \<td>Update an existing pizza\</td>   \</tr>   \<tr>     \<td>DELETE\</td>     \<td>/Pizza/{id}\</td>     \<td>Delete a pizza\</td>   \</tr> \</table>

\<h3>WeatherForecastController\</h3>

Base Route: `/WeatherForecast`

\<table>   \<tr>     \<th>HTTP Method\</th>     \<th>Endpoint\</th>     \<th>Description\</th>   \</tr>   \<tr>     \<td>GET\</td>     \<td>/WeatherForecast\</td>     \<td>Retrieve five generated weather forecasts\</td>   \</tr> \</table>

\<h2>📋 HTTP Status Codes\</h2>

| Status Code     | Description                      |
| --------------- | -------------------------------- |
| 200 OK          | Request successful               |
| 201 Created     | Pizza created successfully       |
| 204 No Content  | Update or delete successful      |
| 400 Bad Request | Invalid request or mismatched ID |
| 404 Not Found   | Pizza record not found           |

\<h2>⚙️ Getting Started\</h2>

\<h3>Prerequisites\</h3>

- .NET SDK
- Visual Studio or Visual Studio Code

\<h3>Installation\</h3>

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd ContosoPizza
```

**3. Restore dependencies**

```bash
dotnet restore
```

**4. Run the application**

```bash
dotnet run
```

**5. Test the API**

Use the local URL displayed in the terminal to test the API endpoints using an HTTP client.

---

## 🎯 Conclusion

ContosoPizza demonstrates the development of RESTful APIs using C# and ASP.NET Core. Through this project, CRUD operations, controller-based architecture, model creation, service implementation, and API response handling are implemented. The project provides a foundation for understanding Web API development and can be extended further by integrating a database and adding more advanced features.
