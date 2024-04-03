# Database Schema Documentation
## Database Name: workPlaceTrackingDB
This database is designed to support the functionality of a workplace tracking system, including worker management, company affiliations, and work area assignments.

## Tables and Fields Overview

- [worker](#worker)
- [company](#company)
- [department](#department)
- [position](#position)
- [worker_company](#worker_company)
- [workArea](#workarea)
- [worker_workArea](#worker_workarea)
- [work_log](#work_log)
- [workArea_files](#workArea_files)

### worker
Stores information about individual workers.

![workerTableDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/45bb1cb9-efba-4145-a3fc-835b8529f7d1)


### company
Stores details about companies.

![companyDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/ef64d366-f1e0-4bcc-a526-1dbfceac9439)


### department
Represents departments within companies.

![departmentDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/365fab30-6222-4121-8b32-9dee1fb4d659)


### position
Stores job positions within departments.

![positionDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/3c5945d8-ced7-4340-8992-54a6cf687c78)


### worker_company
Manages many-to-many relationships between workers and companies.

![worker-companyDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/3a8ce391-5bfd-489e-abcb-33985a542197)


### workArea
Defines specific work areas within or associated with companies.

![workareaDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/66635766-8046-44fa-bb14-119bd622f8a4)


### worker_workArea

Manages the association between workers and their work areas.

![worker-workAreaDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/fda36473-1e15-4136-9828-6728435985ea)

### work_log
Records work periods for individual workers within specific work areas, capturing details about work duration and activities.

![workLog](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/7706244d-cfed-46fa-92eb-21bc3fb711c6)

### workArea_files
Stores files related to specific work areas, including documents and photos, facilitating resource sharing and documentation.

![workAreaFiles](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/09d37a48-f102-42e5-9941-3a66aca3f65f)

## Usage Notes

The `workPlaceTrackingDB` database schema is carefully designed to address various functional requirements of the workplace tracking system. Below are key aspects to consider when working with or expanding upon this system:

### Relationships
- The schema supports **complex relationships**. For instance, workers can be affiliated with multiple companies and hold specific roles within those companies. This flexibility allows for a comprehensive representation of real-world employment scenarios.

### Authentication
- **Security** is paramount, especially concerning authentication. The `password` fields in both the `worker` and `company` tables are designed to store **hashed passwords only**. This measure ensures that sensitive password information is adequately protected against unauthorized access.

### Work Areas
- The `workArea` table, in conjunction with the `worker_workArea` association table, enables the system to **track active workers in specific work areas**. Moreover, the implementation supports the use of **access codes** for work area entry, adding an additional layer of security and control.

This documentation aims to provide a comprehensive overview of the `workPlaceTrackingDB` database schema, outlining the purpose and structure of each table. It serves as an essential guide for developers and database administrators engaged in working with or enhancing the workplace tracking system.
