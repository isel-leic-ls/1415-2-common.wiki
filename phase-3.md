# Phase 3

## Introduction

This document describes the requirements for the third phase of the Software Laboratory project.

## Requirements

### HTTP Server

The main requirement for the third phase is the delivery of an HTTP server able to handle all the `GET` commands developed on the first and second phases.
This server must use the HTTP (Hypertext Transfer Protocol) protocol to receive command requests and return their responses.
The response's contents must use the HTML (Hypertext Markup Language) format and the JSON (JavaScript Object Notation) format.

The console application must also implement the additional `LISTEN /`, which starts the HTTP server. This command receives a `port` parameter containing the TCP port where the server should listen for requests.

### Hypermedia

The responses for any successful request must fulfill the following requirements:

* When the response contains a list, then each item must include a link to the item detail.
For instance, the HTML document returned on a successful `GET` to `/students` must include links on each student, pointing to `/students/{num}`.

* The responses must also contain the links required to ensure the navigability between all the resources, as defined in the following graph.
For instance, the document returned on a successful `GET` to `/teachers/{num}` must contain a link to `/teachers`.

* The server must also accept requests to the `/` path. The result should be a document containing links to `

O servidor deve também aceitar pedidos GET para o caminho /. O resultado deve ser um documento HTML com ligações para os caminhos `/promotions` e `/users`.

Todos os documentos HTML devem conter uma ligação para o caminho /. Estas ligações não são apresentadas no grafo em anexo para não prejudicar a sua legibilidade.
