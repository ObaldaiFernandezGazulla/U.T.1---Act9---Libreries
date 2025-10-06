# Library Management XML – Las Palmas

This project defines an XML and DTD data model to represent information about bookstores and libraries located in Las Palmas de Gran Canaria.  
It includes structured data about employees, clients, and products (books), ensuring validation and consistency through a DTD file.

---

## Getting Started

These instructions will help you open and validate the XML file using its DTD definition on your local machine.

### Prerequisites

You will need:
- A text or XML editor such as [Visual Studio Code](https://code.visualstudio.com/).
- Both project files in the same folder:
  - `libreries.xml`
  - `librery.dtd`

### Installing

A step-by-step guide to run the project locally:

1. Clone or download this repository.  
2. Open the folder containing the XML and DTD files.  
3. Make sure the XML file contains the correct DTD reference:

   ```xml
   <!DOCTYPE libreries SYSTEM "librery.dtd">
   ```

4. Validate the XML structure from your editor (usually under **"Validate XML"** or **"Check DTD"**).  
5. If the structure matches the DTD, the document is valid.

---

## Built With

- [PurpleBooth README Template](https://github.com/PurpleBooth/a-good-readme-template) – Used as the base structure.  
- [W3Schools – DTD Tutorial](https://www.w3schools.com/xml/xml_dtd_intro.asp) – For learning DTD syntax.  
- [MDN Web Docs – XML Introduction](https://developer.mozilla.org/en-US/docs/Web/XML/XML_introduction)

---

## Authors

- **Obal-dai Fernández Gazulla** – *Project Developer*  
  Student of Web Application Development (DAW)

---
---

## Acknowledgments

- Thanks to the tutorials and documentation that supported this work.  
- Inspired by XML and DTD validation exercises for educational purposes.  
- Based on the [PurpleBooth README Template](https://github.com/PurpleBooth/a-good-readme-template).
