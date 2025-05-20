# Deliverable 2

## Table of Contents

- [Logo](#logo)
- [Verbal Model](#verbal-model)
- [Class Diagram](#class-diagram)
- [Architecture](#architecture)
- [Features](#features)
  - [Translation](#translation)
  - [Gold and Silver Price API](#gold-and-silver-price-api)
  - [Unit Testing](#unit-testing)
  - [Rest Endpoint](#rest-endpoint)
  - [Production Deployment](#production-deployment)
  - [Generate authenticity certificate as PDF for selected jewels](#generate-authenticity-certificate-as-pdf-for-selected-jewels)
  - [Generate order receipt as downloadable PDF](#generate-order-receipt-as-downloadable-pdf)





## Logo
![HERZON LOGO](https://github.com/user-attachments/assets/b86e20b3-49da-4af0-b396-452833a37459)


## Verbal Model
HERZON is a Swiss luxury jewelry brand specializing in exclusive and meticulously crafted pieces using the finest Colombian materials, including gold and emeralds. Our platform offers a distinguished selection of fine jewelry, combining Swiss craftsmanship with the wealth of Colombian resources to create elegant and culturally inspired designs.
- **Actors**: Customers, Admins
- **Scope**: Online sales and exclusive auctions of luxury jewelry
- **Problem statement**: While Colombian gold and emeralds are globally recognized for their superior quality, discerning customers often struggle to access them through a platform that maintains the highest Swiss standards of excellence. Luxury buyers demand exclusivity, authenticity, and a seamless, high-end shopping experience when investing in fine jewelry.
- **Solution**: HERZON offers a secure and refined platform where customers can explore and purchase exclusive jewelry crafted from the world's most exquisite Colombian materials. By prioritizing authenticity, exclusivity, and a seamless digital experience, HERZON offers a sophisticated yet simple shopping experience tailored to the expectations of the luxury market

## Class Diagram

[![Class Diagram](https://www.mermaidchart.com/raw/4a53df49-5b98-46ce-92bd-1d09918d090e?theme=light&version=v0.1&format=svg)]([https//www.linktoarchitecturediagram.com](https://www.mermaidchart.com/raw/4a53df49-5b98-46ce-92bd-1d09918d090e?theme=light&version=v0.1&format=svg))

## Architecture

![image](https://github.com/user-attachments/assets/772a7afd-45de-4766-9b96-42fc68946f88)


## Features

### Translation

The app supports multiple languages, allowing users to switch between English, Portuguese, French, German, and Spanish. This feature improves accessibility for a wider audience.

This feature was implemented using the Google Translate API.

<img width="1511" alt="image" src="https://github.com/user-attachments/assets/21c1e9c9-d8cf-4709-ac5e-2abd48507b71" />
<img width="1511" alt="image" src="https://github.com/user-attachments/assets/e772db5b-c4ba-454c-95a0-f9f213d8c954" />

### Gold and Silver Price API

The application now includes a REST endpoint that fetches real-time prices of gold (XAU) and silver (XAG) from GoldAPI and displays them in the header of the website. This feature enhances the user experience by providing up-to-date market information, which is crucial for customers making informed decisions about purchasing luxury jewelry made from precious metals.
This endpoint provides the **current price in USD** for precious metals such as **gold (XAU)** and **silver (XAG)**.

### Endpoint

```
GET https://herzon-teis.duckdns.org/api/metals/prices?metal={metal_symbol}
```

- **`metal_symbol`** can be:
  - `XAU` for gold
  - `XAG` for silver

### Internally Calls

This endpoint securely calls the official [`goldapi.io`](https://www.goldapi.io) API:

```bash
curl -X GET "https://www.goldapi.io/api/XAU/USD" \
  -H "x-access-token: {hidden}" \
  -H "Content-Type: application/json"
```

> ⚠️ The API key is securely stored and **never exposed to clients**.

###  Example Request

```http
GET /api/metals/prices?metal=XAU
Host: herzon-teis.duckdns.org
```

### Example Response

```json
{
  "timestamp": 1746057600,
  "metal": "XAU",
  "currency": "USD",
  "exchange": "FOREXCOM:XAUUSD",
  "symbol": "FOREXCOM:XAUUSD",
  "prev_close_price": 3288.445,
  "open_price": 3288.445,
  "low_price": 3234.48,
  "high_price": 3290.46,
  "open_time": 1746057600,
  "price": 3240.15,
  "ch": -48.3,
  "chp": -1.47,
  "ask": 3240.72
}
```
<img width="1511" alt="image" src="https://github.com/user-attachments/assets/0d6ca06f-37bd-4921-95dd-d75aa5c17d16" />

**Implementation Details**:
- The backend uses a Spring Boot REST controller (`MetalPriceController`) to make HTTP requests to GoldAPI (`https://www.goldapi.io/api/{metal}/USD`) using the `HttpClient` from Java.
- The API key for GoldAPI is securely stored in `application.properties` and injected into the controller using Spring's `@Value` annotation.
- The frontend (`header.html`) uses JavaScript (`fetch`) to call the `/api/metals/prices` endpoint on each reload, updating the displayed prices for gold and silver in the desktop and mobile views.
- Error handling is implemented both in the backend (returning a 500 status with an error message if the request fails) and in the frontend (displaying "No disponible" if the API call fails).

This feature adds significant value to HERZON by providing transparency and real-time market data, aligning with the expectations of luxury customers who value informed purchasing decisions.

### Unit Testing

The application now has two additional unit tests that cover the `utils` package. These tests ensure that the utility functions are working as expected and help maintain code quality. The tests are located in the `src/test/java/com/herzon/utils` directory.
![Unit Testing](./screenshots/unit-testing-2.png)

### Rest Endpoint

The application now includes a REST endpoint that provides a list of all the existing auctions. This endpoint can be accessed via the following URL: `https://herzon-teis.duckdns.org/api/auctions`. The endpoint returns a JSON response containing the details of all auctions.

![Rest Endpoint](./screenshots/rest-endpoint-2.png)

### Generate authenticity certificate as PDF for selected jewels

The app can create a PDF from the item data on an order.
It gives our customers the opportunity to verify the authenticity of our products.
It is also useful for customers who want to sell our products themselves.

![authentic-jewels](https://github.com/user-attachments/assets/4b791147-6a9d-488f-a938-9817a094b6e5)

it's done by an endpoint 

```http
/api/documents/certify
```

!and the result!


![image](https://github.com/user-attachments/assets/c00bf8b7-0a70-47c8-93d6-07870092d459)

It returns a .ZIP file with 1 to N files

**Implementation Details**:
- the app uses an interface to provide services to the controller 
- Use pdfbox dependecy to create the pdfs 
- Use a (`form`) in the front end to pass everything needed.


This provides our clients with a very insightful functionality.

### Generate order receipt as downloadable PDF

The app can create a PDF from the item data on an order.
It generates a single PDF containing all the products, their quantities, and prices.
This is useful for our clients to track their costs and also to keep an official receipt for their purchases, which can be used for accounting or future reference.

![image](https://github.com/user-attachments/assets/925f614d-9867-42dc-accc-fc537f9dd9c0)

It return 1 PDF file with all the information of the user and the jewels

**Implementation Details**:
- the app uses an interface to provide services to the controller 
- Use pdfbox dependecy to create the pdfs 
- Use a (`form`) in the front end to pass everything needed, using the (`CartItem`) table.

This provides our clients with a very usefull functionality.

### Production Deployment

The application was successfully deployed to a production environment using Docker Swarm. The deployment process involved creating a Docker image, pushing it to a container registry, and deploying it to an AWS EC2 instance. The application is now accessible via the domain `herzon-teis.duckdns.org`, and SSL is managed by Nginx Proxy Manager.

![Production Deployment](./screenshots/deployed-application.png)
