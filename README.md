# Lunar Bookshop

A management system for a bookshop: books and shop sections, promotions, purchases, supplier orders, complaints, clients and employees. It was the final project for the Modelling and Analysis of Systems (MAS) course at PJATK.

**Stack:** Java 21 · Spring Boot 3.3 · Spring Data JPA · Thymeleaf · H2 · ModelMapper · springdoc OpenAPI

## What it does

- **Promotions:** the web page lists active promotions and adds books to them. Discounts are 10% for one-time promotions and 20% for seasonal ones, and an expired promotion releases its books.
- **Clients:** clients are regular or VIP. A regular client qualifies for VIP after 15 purchases in a month.
- **Sections:** a section can be divided into subsections, up to a limit set in the configuration. The area is shared between them.
- **Supplier orders:** an order holds several books with their quantities.
- **Complaints:** a client files a complaint about a book, and it is closed with a decision.

## Quick start

You need JDK 21 and Maven.

```bash
git clone https://github.com/akorovai/lunar-bookshop.git
cd lunar-bookshop
mvn spring-boot:run
```

- Web page: `http://localhost:8080/promotions`
- Swagger UI: `http://localhost:8080/swagger`

The app uses a local H2 database and fills it with sample data on start.
