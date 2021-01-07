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

## 3.1 Conference Management

Conference is the atomic unit to manage the dataset. One conference could have a name and a year values and contains one set of conference record including author, submission and review. The sample data record can be found in data folder. In this version, all of the record columns will be saved in the backend, but only the ones needed to be visualized will be processed in IndexedDB.

## 3.2 Presentation Management

A presentation contains a set of visualization and belongs to a conference. In this version the conference of a presentation cannot be changed, which means that we cannot assign a new data sources for an exact presentation unless updating the data record of the conference. Presentations can be shared via a button. The shared presentation can be founded in ChairHub page, and will be displayed in read-only mode on other user side.

## 3.3 Visualization

The core functionality of ChairVisE is to visualize conference metadata. In version 4.0, the visuals are developed by `Chart.js` and `vue-wordcloud`. These components could simply create html `canvas` from a set of input data. There are more visualization component that can be explored and utilized, such as `ECharts`.

# 4. Codebase

## 4.1 Backend

The backend project is based on Springboot and Spring Data JPA. All APIs are written from annotation. If you have picked up some basic knowledge of Springboot and annotation processing in Java, you can easily get the API logic in `controller` package. Spring Data JPA is the database connection component and you can find the data model and queries from the annotations in the `entity` and `repository` packages.

## 4.2 Frontend

Vue.js is the main component in frontend. You may find that the webpages are developed in the `view` folder and the rendering component are in the `component` folder. And there are also helper functions and variables in `util`, `store` and `router` folders.
