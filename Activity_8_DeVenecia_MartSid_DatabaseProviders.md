# Database Providers

**Name:** Mart Sid Dorado De Venecia\
**Date:** November 20, 2026

**Program:** BSCS 1-1

## PART B. COMPLETE THE COMPARISON TABLE

*Table 2. Comparison table format (with example row)*

  ------------------------------------------------------------------------------
                No. Database       Type          License       Best For
                    (Developer)                                
  ----------------- -------------- ------------- ------------- -----------------
                Ex. Microsoft      Relational,   Commercial    Small personal or
                    Access         desktop       (part of      office databases
                    (Microsoft)                  Microsoft     used on one
                                                 365)          computer or by a
                                                               few users

                  1 MySQL (Oracle  Relational    Open-source   Web applications,
                    Corporation)                               content
                                                               management
                                                               systems, and
                                                               read-heavy
                                                               e-commerce
                                                               platforms.

                  2 PostgreSQL     Relational    Open-Source   Data warehousing,
                    (PostgreSQL                                and systems
                    Global                                     requiring strict
                    Development                                data integrity
                    Group)                                     and advanced
                                                               querying.

                  3 SQLite (D.     Relational    Open-source   Local storage
                    Richard Hipp)                              inside mobile
                                                               apps, desktop
                                                               software, and web
                                                               browsers.

                  4 MongoDB        NoSQL         Open-source   Modern web and
                    (MongoDB,      (Document)                  mobile
                    Inc.)                                      applications
                                                               handling rapidly
                                                               changing,
                                                               unstructured, or
                                                               semi-structured
                                                               data.

                  5 Firebase Cloud NoSQL         Commercial    Real-time mobile
                    Firestore      (Document)                  and web
                    (Google)                                   applications
                                                               requiring instant
                                                               data
                                                               synchronization
                                                               and offline
                                                               support across
                                                               user devices.
  ------------------------------------------------------------------------------

## PART C. WRITE A SHORT PROFILE FOR EACH DATABASE

### 1. MySQL

-   **Name and Developer:** MySQL is developed by Oracle Corporation.
-   **Deployment:** MySQL can be downloaded and installed on local
    servers or be deployed in the cloud through managed database
    services such as Oracle MySQL Cloud Service.
-   **Real-World User:** One real-world user is the WordPress, which
    uses MySQL to store site content, user details, and configuration
    data (ACF, 2025).
-   **One Strength:** It is fast for read-heavy workloads and widely
    supported across web hosting environments.
-   **One Limitation:** It offers fewer built-in advanced analytical and
    customization features than PostgreSQL for complex data workloads.

### 2. PostgreSQL

-   **Name and Developer:** PostgreSQL is developed by the PostgreSQL
    Global Development Group.
-   **Deployment:** It can be installed on-premises on your own servers
    or computers, and it is also available as a cloud service from
    providers like AWS, Google Cloud, and Microsoft Azure.
-   **Real-World User:** Instagram uses PostgreSQL to manage large
    volumes of user data and application records reliably (TechPreneur,
    2025).
-   **One Strength:** It handles complex queries and strict data
    integrity rules well, making it dependable for demanding
    applications.
-   **One Limitation:** It uses more memory per connection than simpler
    databases, so it is less suited for very lightweight setups.

### 3. SQLite

-   **Name and Developer:** SQLite is developed by D. Richard Hipp.
-   **Deployment:** It is embedded directly inside an application on a
    local device rather than running as a separate server process.
-   **Real-World User:** Apple uses SQLite across macOS and iOS apps to
    store local data on user devices (SQLite).
-   **One Strength:** It requires no server setup or heavy
    administration and keeps data in a single portable file.
-   **One Limitation:** It is not ideal for heavy simultaneous writes
    across many users over a network because write operations lock the
    database file.

### 4. MongoDB

-   **Name and Developer:** MongoDB is developed by MongoDB, Inc.
-   **Deployment:** It can be installed on-premises on private servers
    or used as a managed cloud service through MongoDB Atlas.
-   **Real-World User:** Stoovo uses MongoDB to support high-volume
    operational data and location-related features (MongoDB., 2022).
-   **One Strength:** Its document-based structure makes it easy to
    store data whose fields change or vary over time.
-   **One Limitation:** Complex multi-collection joins are less
    efficient than in relational databases, and storage usage can grow
    quickly.

### 5. Firebase Cloud Firestore

-   **Name and Developer:** Firebase Cloud Firestore is developed by
    Google.
-   **Deployment:** It is offered as a cloud-hosted database service
    managed on Google's cloud infrastructure.
-   **Real-World User:** The New York Times uses Firebase tools to
    support real-time features and engagement in its mobile apps (Google
    Cloud, 2019).
-   **One Strength:** It syncs data in real time across connected
    devices and supports offline caching on mobile apps.
-   **One Limitation:** Querying options are more limited than SQL
    databases, and usage costs can rise quickly with heavy read/write
    volume.

## PART D. RECOMMEND A DATABASE

1.  **A campus library needs a system to record books, borrowers, and
    loans. Several library staff will use it at the same time from
    different computers.**

    -   For this case, I recommend PostgreSQL. The PostgreSQL is a
        relational database designed for structured data and systems
        that require strict data integrity. A library tracks clear
        relationships between books, borrowers, and loan records, where
        accuracy is essential so records do not conflict. Because
        multiple staff members will access and update records from
        different computers at the same time, a client-server relational
        database would be the best option. Also, according to my
        research, it is well suited for multi-user organizational
        systems that need dependable transactions control.

2.  **A startup is building a mobile chat app. Messages must appear on
    thousands of users' phones in real time, and the data for each
    message can vary (text, photos, stickers).**

    -   For this mobile chat app that has thousands of users, I
        recommend Firebase Cloud Firestore. As I've written on my table
        2, the Firebase Cloud Firestore is best used for Real-time
        mobile and web applications requiring instant data
        synchronization and offline support across user devices. If the
        messages must appear on thousands of user's phones in real time,
        then the Firebase Cloud Firestore would be the best option.
        Because it supports real-time updates across connected devices,
        messages can appear quickly on thousands of users' phones. This
        makes it a strong fit for dynamic, real-time messaging apps.

3.  **A sari-sari store owner wants a simple inventory program on a
    single laptop. There is no internet connection and no separate
    server.**

    -   In this case, I recommend SQLite for it is an embedded
        relational database that is capable of running locally inside an
        application without needing a separate server or an active
        internet connection. For a basic inventory program on a single
        laptop that a sari-sari store owner wants, the SQLite keeps all
        product and stock data neatly organized in a local file. Because
        it is lightweight and requires no server setup or network
        dependency, it fits a standalone single-user computer setup
        well. That makes it practical for a small, offline store system.

## PART E. LIST YOUR REFERENCES

Cree, J. (2024, February 7). MySQL licensing explained: Understanding
license implications of deploying MySQL. Version 1 / Medium.
https://medium.com/version-1/mysql-licensing-explained-d696460f8bf0

Erickson, J. (2024, August 29). MySQL: Understanding what it is and how
it's used. Oracle ASEAN.
https://www.oracle.com/asean/mysql/what-is-mysql/

Firebase. (n.d.). Firestore. Google.
https://firebase.google.com/docs/firestore

MongoDB. (n.d.). MongoDB: The intelligent data platform for the AI era.
https://www.mongodb.com/

SQLite. (n.d.). SQLite developers \[Draft\].
https://www2.sqlite.org/draft/matrix/crew.html

SQLite. (2025, May 31). Appropriate uses for SQLite.
https://www.sqlite.org/whentouse.html

Who are the PGDG? (n.d.). CYBERTEC.
https://www.cybertec-postgresql.com/en/who-are-the-pgdg/

Ganesh, A., & McGrath, D. (2019, February 1). NoSQL for the serverless
age: Announcing Cloud Firestore general availability and updates. Google
Cloud Blog.
https://cloud.google.com/blog/products/databases/announcing-cloud-firestore-general-availability-and-updates

Poulson, I. (2025, July 4). How WordPress uses MySQL to store and
retrieve your data. Advanced Custom Fields.
https://www.advancedcustomfields.com/blog/wordpress-mysql/

Purohit, S. R. (2022, October 17). Built with MongoDB: Stoovo. MongoDB.
https://www.mongodb.com/company/blog/innovation/built-mongodb-stoovo

SQLite. (n.d.). Well-known users of SQLite.
https://www.sqlite.org/famous.html

Techpreneurr. (n.d.). How Instagram still runs on PostgreSQL while
everyone else chases NoSQL. Medium.
https://techpreneurr.medium.com/how-instagram-still-runs-on-postgresql-while-everyone-else-chases-nosql-4aa099fa044b
