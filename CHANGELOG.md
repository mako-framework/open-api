### 4.1.2 <small>(2026-12-28)</small>

#### New

* Mako 13 compatibility.

--------------------------------------------------------

### 4.1.1 <small>(2026-07-28)</small>

#### Bugfixes

* Fixed Swagger UI server selector bug caused by non-documented breaking change.

--------------------------------------------------------

### 4.1.0 <small>(2026-07-17)</small>

#### Changes

* Removed dependency on `cebe/php-openapi`.

--------------------------------------------------------

### 4.0.1 <small>(2026-01-05)</small>

#### Bugfixes

* Fixed bug when generating cached routes with a relative path to the spec file.

--------------------------------------------------------

### 4.0.0 <small>(2026-01-05)</small>

#### New

* Added support for more string formats when generating routes:
	- date
	- date-time
	- byte
* Added support for custom string patterns using the `pattern` keyword.
* Automatic dark/light mode for the Swagger UI based on system settings.
* Improved spec generation.

#### Changes

* Bumped requirements to Mako 12+ and PHP 8.5+
* Dropped support for the non-official `regex:...` format (replaced by `pattern`).
* Updated dependencies.
* The UI is now specified using the `Ui` enum.

--------------------------------------------------------

### 3.1.0 <small>(2025-09-05)</small>

#### New

* Added Elements UI.
* Added Scalar UI.

--------------------------------------------------------

### 3.0.1 <small>(2025-09-05)</small>

#### Updates

* Updated Swagger UI to the latest version.

--------------------------------------------------------

### 3.0.0 <small>(2025-01-03)</small>

#### Changes

* Bumped requirements to Mako 11+ and PHP 8.4+

--------------------------------------------------------

### 2.2.1 <small>(2024-10-29)</small>

#### Bugfixes

* Ensure that the Swagger UI docs work if "clean URLs" are disabled.

--------------------------------------------------------

### 2.2.0 <small>(2023-11-23)</small>

#### New

* Added a controller that exposes three endpoints:
	- The OpenApi spec
	- A Redoc UI
	- A Swagger UI
* Added a new route registrar class:
	- Registers routes from a cache file or at runtime from the OpenApi yaml spec.
	- Automatically registers `/openapi/spec` route that exposes the OpenApi spec.
	- Automatically registers `/openapi/docs` route that exposes a Swagger UI or Redoc UI.

--------------------------------------------------------

### 2.1.0 <small>(2023-11-23)</small>

#### New

* Now possible to specify the OpenApi version when generating the spec (3.0.0 or 3.1.0).

#### Bugfixes

* The spec generator now supports the new Mako 10 directory structure as well as the legacy structure.

--------------------------------------------------------

### 2.0.0 <small>(2023-11-23)</small>

#### Changes

* Bumped requirements to Mako 10+ and PHP 8.1+

--------------------------------------------------------

### 1.2.4 <small>(2023-04-18)</small>

#### Bugfixes

* A format is no longer required for integers.

--------------------------------------------------------

### 1.2.3 <small>(2023-02-15)</small>

#### Bugfixes

* It is now possible to specify the output path of the generated route file.

--------------------------------------------------------

### 1.2.2 <small>(2023-01-31)</small>

#### Bugfixes

* Parameters are now supported on both the path level and the operation level.

--------------------------------------------------------

### 1.2.1 <small>(2023-01-27)</small>

#### Bugfixes

* The `OpenApiTrait::getRouteName()` method now supports invokable classes.

--------------------------------------------------------

### 1.2.0 <small>(2023-01-26)</small>

#### New

* Added `no-dot` path parameter pattern.
* Added possibility of defining custom regex based path parameter patterns.

--------------------------------------------------------

### 1.1.1 <small>(2023-01-26)</small>

#### Bugfixes

* Only base route parameter patterns on path parameters.

--------------------------------------------------------

### 1.1.0 <small>(2023-01-26)</small>

#### New

* Added a helper trait with the following methods:
	- `OpenApiTrait::getRouteName()`
* Added experimental support for route parameter patterns based on parameter formats.

#### Bugfixes

* Path parameters are parsed on path level instead of on request method level.

--------------------------------------------------------

### 1.0.0 <small>(2022-12-22)</small>

Initial release 🎉
