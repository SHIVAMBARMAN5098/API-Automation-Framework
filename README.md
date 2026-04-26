# API-Automation-Framework

# 🚀 API Automation Testing Framework

## 📌 Project Overview

This project is an API Automation Testing Framework developed using **Java, Rest Assured, and TestNG**.
It is designed to validate backend APIs with proper test design, scalability, and reusability.

The framework covers:

* Functional testing of APIs
* Positive, Negative, and Edge case validation
* Scalable and reusable architecture

---

## 🛠️ Tech Stack

* Java
* Rest Assured
* TestNG
* Maven
* JSON

---

## 📂 Project Structure

```
api-automation/
│
├── src/test/java
│   ├── base
│   │     └── BaseTest.java
│   │
│   ├── tests
│   │     ├── TransactionTest.java
│   │     └── SummaryTest.java
│   │
│   ├── utils
│   │     └── APIClient.java
│
├── src/test/resources
│   └── testdata.json
│
├── testng.xml
├── pom.xml
└── README.md
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```
git clone https://github.com/your-username/api-automation-framework.git
```

### 2. Navigate to project

```
cd api-automation-framework
```

### 3. Install dependencies

```
mvn clean install
```

---

## ▶️ How to Run Tests

### Run all tests:

```
mvn test
```

### Run using TestNG XML:

```
mvn test -DsuiteXmlFile=testng.xml
```

---

## 🧪 Test Coverage

### ✅ Positive Testing

* Valid API requests return expected results

### ❌ Negative Testing

* Invalid inputs handled properly
* Proper error messages returned

### ⚠️ Edge Cases

* Large input data
* Empty fields
* Missing parameters

---

## 📊 Assertions & Validations

* Status Code Validation
* Response Body Validation
* JSON Data Verification

---

## 📝 Logging

* Request and Response logging enabled
* Helps in debugging and tracking failures

---

## ⚡ Features

* Reusable API client methods
* Clean and scalable structure
* Easy to extend with new test cases
* Supports parallel execution (TestNG)

---

## 🔁 CI/CD Ready

The framework can be integrated with CI/CD tools like GitHub Actions to automate test execution.

---

## 📌 Future Enhancements

* Allure Reporting
* Retry Mechanism
* API Schema Validation
* Docker Integratio

  Base Class — 

package base;

import io.restassured.RestAssured;
import org.testng.annotations.BeforeClass;

public class BaseTest {

    @BeforeClass
    public void setup() {
        RestAssured.baseURI = "https://api.example.com";
    }
}

API Client — 

package utils;

import io.restassured.response.Response;
import static io.restassured.RestAssured.*;

public class APIClient {

    public static Response createTransaction(String body) {
        return given()
                .header("Content-Type", "application/json")
                .body(body)
                .when()
                .post("/transactions");
    }

    public static Response getTransactions(int userId) {
        return given()
                .queryParam("user_id", userId)
                .when()
                .get("/transactions");
    }

    public static Response getSummary(int userId) {
        return given()
                .queryParam("user_id", userId)
                .when()
                .get("/summary");
    }
}


Test Case — 

package tests;

import base.BaseTest;
import io.restassured.response.Response;
import org.testng.Assert;
import org.testng.annotations.Test;
import utils.APIClient;

public class TransactionTest extends BaseTest {

    @Test
    public void testCreateTransactionValid() {

        String body = "{ \"user_id\":1, \"amount\":100, \"type\":\"credit\" }";

        Response response = APIClient.createTransaction(body);

        Assert.assertEquals(response.getStatusCode(), 201);
        Assert.assertTrue(response.asString().contains("100"));
    }

    @Test
    public void testInvalidTransaction() {

        String body = "{ \"user_id\":\"\", \"amount\":\"abc\" }";

        Response response = APIClient.createTransaction(body);

        Assert.assertEquals(response.getStatusCode(), 400);
    }

    @Test
    public void testLargeAmount() {

        String body = "{ \"user_id\":1, \"amount\":999999999, \"type\":\"credit\" }";

        Response response = APIClient.createTransaction(body);

        Assert.assertTrue(response.getStatusCode() == 200 || response.getStatusCode() == 201);
    }
}

Summary Test —-

package tests;

import base.BaseTest;
import io.restassured.response.Response;
import org.testng.Assert;
import org.testng.annotations.Test;
import utils.APIClient;

public class SummaryTest extends BaseTest {

    @Test
    public void testGetSummary() {

        Response response = APIClient.getSummary(1);

        Assert.assertEquals(response.getStatusCode(), 200);
        Assert.assertTrue(response.asString().contains("balance"));
    }
}


Your Name - Shivam Barman
GitHub: https://github.com/SHIVAMBARMAN5098/
