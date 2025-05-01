# Deliverable 2

## Table of Contents

- [Logo](#logo)
- [Verbal Model](#verbal-model)
- [Class Diagram](#class-diagram)
- [Architecture](#architecture)
- [Features](#features)
  - [Translation](#translation)
  - [Unit Testing](#unit-testing)
  - [Rest Endpoint](#rest-endpoint)
  - [Production Deployment](#production-deployment)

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

![image](https://github.com/user-attachments/assets/02e12468-b2c3-489b-ac71-da62429c264c)

## Features

### Translation

The app supports multiple languages, allowing users to switch between English, Portuguese, French, German, and Spanish. This feature improves accessibility for a wider audience.

This feature was implemented using the Google Translate API.

<img width="1511" alt="image" src="https://github.com/user-attachments/assets/21c1e9c9-d8cf-4709-ac5e-2abd48507b71" />
<img width="1511" alt="image" src="https://github.com/user-attachments/assets/e772db5b-c4ba-454c-95a0-f9f213d8c954" />

### Unit Testing

The application now has two additional unit tests that cover the `utils` package. These tests ensure that the utility functions are working as expected and help maintain code quality. The tests are located in the `src/test/java/com/herzon/utils` directory.
![Unit Testing](./screenshots/unit-testing-2.png)

### Rest Endpoint

The application now includes a REST endpoint that provides a list of all the existing auctions. This endpoint can be accessed via the following URL: `https://herzon-teis.duckdns.org/api/auctions`. The endpoint returns a JSON response containing the details of all auctions.

![Rest Endpoint](./screenshots/rest-endpoint-2.png)

### Production Deployment

The application was successfully deployed to a production environment using Docker Swarm. The deployment process involved creating a Docker image, pushing it to a container registry, and deploying it to an AWS EC2 instance. The application is now accessible via the domain `herzon-teis.duckdns.org`, and SSL is managed by Nginx Proxy Manager.

![Production Deployment](./screenshots/deployed-application.png)
