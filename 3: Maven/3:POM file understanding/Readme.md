**POM File Understanding**

---

## 📌 Table of Contents

1. [What is a POM File?](#what-is-a-pom-file)
2. [POM File Structure](#pom-file-structure)
3. [Parent Section](#parent-section)
4. [Project Coordinates (GAV)](#project-coordinates-gav)
5. [Properties](#properties)
6. [Repositories](#repositories)
7. [Dependencies](#dependencies)
8. [Build & Plugins](#build--plugins)

---

[![Slide 1](./Images/Slide1.png)](./Images/Slide1.png)

Maven **reads the POM** to understand how to build the project.

---

# 🗂 POM File Structure

[![Slide 2](./Images/POM_Structure.png)](./Images/POM_Structure.png)

A typical POM file contains:

1. **Parent**
2. **Project coordinates (groupId, artifactId, version)**
3. **Properties**
4. **Dependencies**
5. **Repositories** (optional)
6. **Build Plugins**

Below is your actual annotated POM diagram for reference:

[![Slide 3](./Images/POM_Annotated.png)](./Images/POM_Annotated.png)

---

# 🧱 Parent Section

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.3</version>
    <relativePath/>
</parent>
```
