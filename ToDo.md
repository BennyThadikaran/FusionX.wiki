### Currently no additional features are being planned.

This was a learning project and making the project feature complete is not a priority.

My current focus is on documentation, bug fixes and adding tests.

- `E2E testing` on major routes
- `customer review and rating` system.
- Email subscription and transactional email using services like MailChimp api.
- Update product inventory from admin section.
- Add update feature to python template system to allow batch updating of product listings.
- Implement a Docker file and CI/CD pipeline using Github actions.

Adding new product categories requires manually updating the main navigation templates and the breadcrumb middleware. These are all hard coded. Move the category mappings to the database and dynamically update them. Cache the category mappings permanently into the application and only update them when a new category listing is added to the database.