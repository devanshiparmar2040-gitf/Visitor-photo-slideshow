# GatherFrame – Visitor Photo Slideshow

GatherFrame is a browser-based photo-sharing kiosk built with **PHP, MySQL, HTML, CSS, and vanilla JavaScript**. Visitors can upload photos from a shared kiosk. Uploaded photos are stored on the server and added to a queue that is played on a separate slideshow screen, such as a TV or large monitor.

The project does not require a PHP framework or Composer.

## 1. Main Features

### Visitor upload page
- Visitors enter their name and can optionally enter the last four digits of their phone number.
- Visitors select one or more JPEG, PNG, or WebP images.
- A consent checkbox is required before an upload is accepted.
- Selected images are previewed before submission.
- The upload page displays a confirmation after a successful upload.

### Slideshow display
- A separate display page is designed for a TV or full-screen monitor.
- The display checks the server for the next slideshow job at regular intervals.
- Photos in a job are shown in sequence.
- The display automatically requests the next job after the current job finishes.
- When there are no pending jobs, the display shows **“Waiting for the next visitor.”**

### My Photos
- A visitor can look up previously uploaded photos using the same name and last four phone digits.
- Visitors can select and delete their own photos.
- If the last four digits were not provided during upload, the visitor is treated as a new visitor on a later visit.

### Operator administration
- An operator page is available at `admin.php`.
- Access is protected by an operator PIN.
- The operator can view uploaded photos and delete photos when required.
- The operator page is separate from the visitor navigation.

### Data and upload handling
- MySQL stores visitor details, photo metadata, slideshow jobs, and rate-limit records.
- Image files are stored in the `uploads/` directory using generated filenames.
- The application checks the uploaded file type and applies file-size and upload-count limits.
- Old photos and inactive visitor records can be removed according to the configured retention period.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| PHP 8.1 or later | Server-side logic and API endpoints |
| MySQL 8 / MariaDB 10.2.1 or later | Stores application data |
| HTML5 | Page structure and forms |
| CSS3 | Responsive layout and styling |
| JavaScript (ES modules) | Upload interaction and slideshow behaviour |
| XAMPP | Local Apache and MySQL development environment |
| PDO | PHP database access |

Required PHP extensions:
- `pdo_mysql`
- `fileinfo`
- `mbstring`

These extensions are normally enabled in standard XAMPP installations.

## 3. Requirements

Before running the project, install:

1. XAMPP with Apache, PHP, and MySQL/MariaDB.
2. A modern browser such as Chrome, Firefox, or Edge.
3. PHP 8.1 or later.

## 4. Installation on Windows using XAMPP

### Step 1 – Start XAMPP

1. Open the XAMPP Control Panel.
2. Start **Apache**.
3. Start **MySQL**.
4. Confirm that both services show as running.

### Step 2 – Copy the project

1. Extract the project ZIP file.
2. Copy the `visitor-photo-slideshow` folder into:

   `C:\xampp\htdocs\`

3. Confirm that the main PHP file is located at:

   `C:\xampp\htdocs\visitor-photo-slideshow\index.php`

Do not create an extra nested project folder by mistake.

### Step 3 – Configure the database

The project includes `config.sample.php`.

1. Open the project folder.
2. Make a copy of `config.sample.php`.
3. Rename the copy to `config.php`.
4. Open `config.php` and check the database settings.

Typical XAMPP settings are:

```php
'db' => [
    'host'     => '127.0.0.1',
    'port'     => 3306,
    'name'     => 'visitor_photo_slideshow',
    'user'     => 'root',
    'password' => '',
],
```

If your MySQL root account has a password or uses a different port, update these values.

The application creates the database and required tables automatically on its first successful database connection, provided the configured MySQL account has permission to create the database. You can also create the database manually and import `sql/schema.sql` using phpMyAdmin.

### Step 4 – Open the website

Open the following address in your browser:

`http://localhost/visitor-photo-slideshow/`

The visitor upload page should appear.

### Step 5 – Open the slideshow

Open this address in another browser tab or on the screen connected to the TV:

`http://localhost/visitor-photo-slideshow/display.php`

For a TV display, press **F11** to enter full-screen mode.

### Step 6 – Open the operator page

The operator page is available at:

`http://localhost/visitor-photo-slideshow/admin.php`

The sample configuration contains a demo PIN. Change it before using the application outside a local demonstration.

## 5. Configuration

The settings are stored in `config.php`. Important options include:

| Setting | Purpose |
|---|---|
| `db.host` | MySQL server host |
| `db.port` | MySQL server port |
| `db.name` | Application database name |
| `db.user` | MySQL username |
| `db.password` | MySQL password |
| `operator_pin_hash` | Hashed operator PIN |
| `session_hours` | Operator session duration |
| `max_file_mb` | Maximum size of one image in MB |
| `max_files` | Maximum number of images in one upload |
| `max_prior_slides` | Maximum number of earlier photos included for a returning visitor |
| `retention_days` | Age after which old photos and inactive visitor records may be removed; `0` disables retention cleanup |
| `queue_stale_minutes` | Maximum age of a pending slideshow job |
| `slide_duration_ms` | Display duration for each slide, in milliseconds |
| `poll_interval_ms` | Time between slideshow feed checks, in milliseconds |
| `debug` | Shows detailed API exception messages when enabled |

For a local development environment, `debug` can temporarily be enabled to help diagnose errors. Disable it for a public or production deployment.

### Change the operator PIN

Generate a password hash using the PHP command line. In a standard XAMPP installation, run this in Command Prompt:

```bat
C:\xampp\php\php.exe -r "echo password_hash('YOUR_NEW_PIN', PASSWORD_DEFAULT);"
```

Copy the generated hash into the `operator_pin_hash` setting in `config.php`. Do not store the plain PIN in that setting.

## 6. Project Folder Structure

```text
visitor-photo-slideshow/
│
├── index.php                  Visitor upload and My Photos page
├── display.php                Full-screen slideshow page
├── admin.php                  PIN-protected operator page
├── config.sample.php          Example application configuration
├── config.php                 Local configuration (create this file)
├── .htaccess                  Access restrictions
│
├── api/
│   ├── upload.php             Receives and validates photo uploads
│   ├── feed.php               Returns the next pending slideshow job
│   ├── advance.php            Marks a slideshow job as completed
│   ├── file.php               Serves an uploaded image
│   ├── my-photos.php          Visitor photo lookup and deletion
│   ├── admin-login.php        Operator login
│   ├── admin-logout.php       Operator logout
│   └── admin-photos.php       Operator photo listing and deletion
│
├── assets/
│   ├── css/
│   │   └── style.css          Website styles and responsive layout
│   ├── js/
│   │   ├── api.js             Browser API request helpers
│   │   ├── kiosk.js           Visitor upload and My Photos behaviour
│   │   ├── display.js         Slideshow polling and playback
│   │   ├── admin.js           Operator page behaviour
│   │   ├── ui.js              Shared interface helpers
│   │   └── validation.js      Form validation
│   └── favicon.svg            Website icon
│
├── partials/
│   ├── head.php               Shared HTML head
│   ├── scripts.php            Shared JavaScript configuration
│   └── fields.php             Reusable form fields
│
├── src/
│   ├── bootstrap.php          Shared application setup and API helpers
│   ├── db.php                 Database connection and schema setup
│   ├── auth.php               Operator authentication
│   ├── visitors.php           Visitor records and identity matching
│   ├── photos.php             Photo storage and photo operations
│   ├── jobs.php               Slideshow queue management
│   ├── validation.php         Server-side validation
│   └── rate_limit.php         Request rate limiting
│
├── sql/
│   └── schema.sql             Database table definitions
│
└── uploads/                   Uploaded image files
```

## 7. Database Tables

The application uses the following tables in the `visitor_photo_slideshow` database:

| Table | Purpose |
|---|---|
| `visitors` | Stores visitor name, optional last four phone digits, and consent information |
| `photos` | Stores image metadata and the visitor associated with each image |
| `jobs` | Stores slideshow queue jobs and their completion status |
| `rate_limits` | Tracks selected requests to limit repeated failed attempts |

The actual image files are stored in `uploads/`. The database stores their filenames and other metadata, not the image bytes.

## 8. How the Application Works

### Photo upload process

1. A visitor opens the upload page.
2. The visitor enters their name and optionally the last four phone digits.
3. The visitor selects photos and accepts the consent statement.
4. The browser sends the form and image files to `api/upload.php`.
5. PHP validates the input and saves the image files in `uploads/`.
6. Visitor and photo details are stored in MySQL.
7. A slideshow job is created in the `jobs` table.
8. The visitor receives an upload confirmation.

### Slideshow process

1. The display page loads `assets/js/display.js`.
2. JavaScript periodically requests `api/feed.php`.
3. PHP checks the `jobs` table for the oldest pending job.
4. The API returns the job and the image URLs.
5. The browser loads and displays the images.
6. After the job is played, the browser sends its ID to `api/advance.php`.
7. PHP marks that job as completed.
8. The display requests the next pending job.

If there are no pending jobs, `api/feed.php` returns:

```json
{
  "job": null
}
```

This is the normal idle response when no playable pending job is available. It does not, by itself, prove that the database connection has failed.

## 9. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `api/upload.php` | Uploads visitor photos |
| GET | `api/feed.php` | Gets the next slideshow job |
| POST | `api/advance.php` | Marks a slideshow job completed |
| GET | `api/file.php?f=FILENAME` | Returns an uploaded image |
| POST | `api/my-photos.php` | Finds a visitor's photos |
| DELETE | `api/my-photos.php` | Deletes selected visitor photos |
| POST | `api/admin-login.php` | Starts an operator session |
| POST | `api/admin-logout.php` | Ends an operator session |
| GET | `api/admin-photos.php` | Lists photos for the operator |
| DELETE | `api/admin-photos.php` | Deletes a photo as the operator |

API errors use a JSON response containing a `code` and a `message`. Some validation errors also include a `fields` object.

## 10. Troubleshooting

### Apache does not start
- Check whether another application is using port 80 or 443.
- Review the Apache error log in XAMPP.
- Resolve the port conflict or configure Apache to use another port.

### MySQL does not start
- Check whether another MySQL service is already using port 3306.
- Confirm the configured database port.
- Review the MySQL error log in XAMPP.

### Database connection error
- Confirm that MySQL is running.
- Check the host, port, database name, username, and password in `config.php`.
- Confirm that the MySQL account has permission to access or create the database.

### Photo upload fails
- Confirm that the `uploads/` directory exists and is writable by PHP.
- Check `upload_max_filesize` and `post_max_size` in `php.ini`.
- Check the `max_file_mb` and `max_files` settings in `config.php`.
- Confirm that the selected image is JPEG, PNG, or WebP.

### Slideshow says “Waiting for the next visitor”
- First confirm that an upload completed successfully.
- Open `api/feed.php` and inspect its JSON response.
- If the response is `{"job":null}`, the feed currently has no playable pending job.
- Check the `jobs` table. A job with `completed_at` set is no longer pending.
- If a pending job exists, check that its `photo_ids` refer to rows in `photos`.
- Confirm that the referenced image file exists in `uploads/`.
- Test the image using its URL returned by the feed or the `api/file.php` endpoint.
- Check the browser Developer Tools Console and Network tabs for failed image requests or API errors.
- Check the Apache PHP error log for server-side errors.

Do not delete database records or reinstall the database as an initial troubleshooting step. Back up the database and `uploads/` directory before making changes.

## 11. Privacy and Security Notes

- Photo upload requires visitor consent.
- Image files use generated filenames rather than visitor names.
- The application limits image types, sizes, and upload counts.
- The operator area uses a hashed PIN and a session.
- Selected endpoints apply request rate limiting.
- Uploaded images are served through `api/file.php` rather than by exposing the upload directory as a public file listing.
- The application is intended for local or controlled use. Review authentication, HTTPS, server permissions, backups, and privacy requirements before deploying it publicly.

## 12. Limitations

- The application accepts JPEG, PNG, and WebP images; HEIC conversion is not included.
- The application does not include an upload progress bar.
- The operator photo list does not include pagination.
- Visitor matching uses a name and optional last four phone digits, which is not strong identity verification.
- Slideshow playback depends on the browser remaining open and able to reach the PHP server.

## 13. Project Summary

GatherFrame provides a simple way for visitors to share photos through a common kiosk and display them as a slideshow on a separate screen. PHP handles uploads and application logic, MySQL stores visitor and slideshow queue data, and JavaScript manages the interactive pages and automatic slideshow playback.
