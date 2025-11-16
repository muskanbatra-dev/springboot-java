**Maven Intro and its advanatages**

---

## 📌 Table of Contents

1. [What is Maven?](#-what-is-maven)
2. [Why Do We Use Maven?](#-why-do-we-use-maven)
3. [Advantages of Maven](#-advantages-of-maven)

---

# What is Maven?

[![Slide 1](./Images/Slide1.png)](./Images/Slide1.png)

Maven is a **project management and build automation tool** used in Java applications.

It helps with:

- Build Generation
- Dependency Resolution
- Documentation

---

## Maven uses POM (Project Object Model) to achieve this

`pom.xml` contains:

- Project configuration
- Dependencies
- Plugins
- Build lifecycle instructions

---

## When a "mvn" command is run

Maven:

1. Looks for **pom.xml** in the current directory
2. Reads dependencies, plugins, build instructions
3. Executes the requested phase (clean, compile, package, install…)

---

# Why Do We Use Maven?

We use Maven because it **simplifies, automates, and standardizes** Java development.

---

### ✔ 1. Easy Dependency Management

Instead of manually downloading JAR files, we declare them in `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

```
