![workAreaTableDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/54716a3f-b171-4630-b6f2-1e09a2d2c567)
![companyTableDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/aa09bb4f-6e14-438a-8745-a4a9e1962edc)
![workerTableDoc](https://github.com/KimRautiainen/WorkplaceTrackerBackend/assets/103430042/5b62bfae-8818-4915-bc47-d97d47ded15f)


Relationships
Each worker is associated with a company through the company_id foreign key in the worker table.
Each workArea is linked to a company, indicating that the work area is designated for use by the company. This relationship is established through the company_id foreign key in the workArea table.