# XML Library Management – Las Palmas

This project defines an XML data model and DTD to represent information about bookstores and libraries located in Las Palmas de Gran Canaria.  
It includes structured data about employees, customers, and products (books), ensuring validation and consistency through a DTD file.
---

## Introduction

These instructions will help you open and validate the XML file using its DTD definition on your local computer.

### Prerequisites

You will need:
- A text or XML editor such as [Visual Studio Code](https://code.visualstudio.com/)
- Both project files in the same folder:
  - `libreries.xml`
  - `librery.dtd`

### Installation

Step-by-step guide to running the project locally:

1. Clone or download this repository.
2. Open the folder containing the XML and DTD files.
3. Make sure the XML file contains the correct DTD reference:

```xml
  <!DOCTYPE libreries SYSTEM “librery.dtd”>