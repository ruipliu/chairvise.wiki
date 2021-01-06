# 1. About ChairVisE

ChairVisE is an web application for visualising conference metadata. In previous version 3.0, ChairVisE developed a frontend-backend seperated application with importing data visualising into charts. But there are problems inside previous version so we decide to rebuild a new version of ChairVisE.

The new version contains less functionality but direct user workflow. The data structure is also redesigned. Hence th

# 2. Technical Stack

Frontend: Vue.js, VueX, IndexedDB, Chart.js, Node.js, npm.

Backend: Java, Spring Boot, Maven, MySQL

To quickly pick up the technical stack, you may refer to the official sites of these components.

# 3. Functionalities

The functionalities of ChairVisE 4.0 contain conference management, presentation management and chairhub, which use IndexedDB for frontend data storage and processing and MySQL database for data backup.

The data model can be explained as below.

```
- User
  - Conference
    - Conference name & year
    - Presentations
      - Presentation name & description
      - Visualizations
```

## Conference Management

Conference is the atomic unit to manage the dataset. One conference could have a name and a year values and contains one set of conference record including author, submission and review. The sample data record can be found in data folder. In this version, all of the record columns will be saved in the backend, but only the ones needed to be visualized will be processed in IndexedDB.

## Presentation Management

A presentation contains a set of visualization and belongs to a conference. In this version the conference of a presentation cannot be changed, which means that we cannot assign a new data sources for an exact presentation unless updating the data record of the conference.