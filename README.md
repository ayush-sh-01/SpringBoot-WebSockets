# Spring Boot WebSocket Chat

A simple real-time chat application built using **Spring Boot WebSocket and STOMP**.

## Features

* Real-time public chat
* Private user-to-user messaging
* STOMP messaging
* SockJS support
* Thymeleaf frontend

## Tech Stack

* Java 17
* Spring Boot
* Spring WebSocket
* STOMP
* SockJS
* Thymeleaf
* Maven

## How It Works

```text
Client
   ↓
WebSocket + STOMP
   ↓
Spring Boot
   ├── /topic/public  → Public Messages
   └── /queue/private → Private Messages
```

Public messages are sent through:

```text
/app/chat.sendMessage
```

Private messages are sent through:

```text
/app/chat.private
```

WebSocket connection:

```text
/ws
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/ayush-sh-01/SpringBoot-WebSockets.git
cd SpringBoot-WebSockets
```

Run the application:

```bash
mvn spring-boot:run
```

Then open the application in your browser.

## Project Structure

```text
src/main/java/
├── config/
├── controller/
└── dto/

src/main/resources/
└── templates/
```



[View Repository](https://github.com/ayush-sh-01/SpringBoot-WebSockets)
