## Table of Contents

- [[#Models]]
- [[#Pages]]
    - [[#Agency Page]]
    - [[#Property Search]]
    - [[#Property Details]]
    - [[#Signup Page]]
    - [[#Login Page]]
    - [[#Create Property Page]]
    - [[#Edit Property Page]]
    - [[#Create Agency Page]]
    - [[#Edit Agency Page]]
- [[#Components]]
    - [[#Navbar]]
    - [[#NavbarLink]]
    - [[#PropertiesContainer]]
    - [[#PropertiesFilter]]
    - [[#PropertyFilterOption]]
    - [[#PropertiesGrid]]
    - [[#PropertyCard]]
    - [[#PropertyGallery]]
    - [[#Hero]]
- [[#Authorization]]
- [[#Endpoints]]
- [[#Future Feature Roadmap]]

## Models

[Agency]

logo: ImageField
name: string
tagline: string
about: string
primary_bg_color: string
primary_text_color: string
secondary_bg_color: string
secondary_text_color: string
_properties_: parent foreign key (one-to-many) to Property
_agent_: parent foreign key (one-to-one) to Agent

[AgencyAdmin]

email: EmailField
password: string
_agency_: child foreign key to Agency

[Property]

title: string
description: string
contact: string
city: string
price: number
area: string
listing_type: string enum
_photos_: parent foreign key (one-to-many) to PropertyPhoto
_features_: many-to-many field to PropertyFeature
_property_: child foreign key to Agency
_tags_: many-to-many foreign key to PropertyTag
_agency_: child foreign key (many-to-one) of Agency

[PropertyPhoto]

photo: ImageField
photo_alt_text: string
_property_: child foreign key (many-to-one) to Property

[PropertyFeature]

feature_name: string
_properties_: many-to-many field to Property features key

[PropertyTag]

tag_name: string
_property_: many-to-many foreign key to Property

## Pages

### Agency Page

Components:
- [[#Navbar]]
- [[#Hero]]
- [[#PropertiesContainer]]

Other:
- description (agency.about)

This is the page where visitors can read about the agency.

The description will just be a block of text at the bottom of the page.

Primary & secondary brand colors (agency.primary_bg_color,
agency.primary_text_color, etc.) will alter the color of the navbar and hero.

Endpoints called: `GET /agencies/{id}`

### Property Search

Components:
- [[#Navbar]]
- [[#PropertiesContainer]]

This is the page where visitors can search for and filter properties.

Endpoint called: `GET /properties`

### Property Details

Components:
- [[#Navbar]]
- [[#PropertyGallery]]

Other:
- Description of the property (property.description)
- Listing of features (property.features)
- Contact details (property.contact)
- Tags listing (property.tags)
- Price details (property.price)
- Listing type (property.listing_type)
- City (property.city)
- Area (property.area)
- Agency (property.agency)

This is the page for an individual property.

Navbar either a consistent color throughout the site, or matches the agency's
colors.
Top of the page is the photo gallery.
Below the gallery is all of the info about the property (description, contact, etc.)

Endpoint called: `GET /properties/{id}`

### Signup Page

Components:
- [[#Navbar]]

Other:
- signup form

Endpoint called: `POST /accounts/signup`

### Login Page

Components:
- [[#Navbar]]

Other:
- login form

Endpoint called: `POST /accounts/login`

### Create Property Page

Components:
- [[#Navbar]]

Other:
- create property form

Endpoint called: `POST /properties`

### Edit Property Page

Components:
- [[#Navbar]]

Other:
- edit property form
- delete property option

Endpoints called: 
- `GET /properties/{id}`
- `PATCH /properties/{id}`
- `DELETE /properties/{id}`

### Create Agency Page

Components:
- [[#Navbar]]

Other:
- create agency form

Endpoint called: `POST /agencies`

### Edit Agency Page

Components:
- [[#Navbar]]

Other:
- edit agency form
- delete agency option

Endpoints called: 
- `GET /agencies/{id}`
- `PATCH /agencies/{id}`
- `DELETE /agencies/{id}`

## Components

### Navbar

- [[#NavbarLink]]

### NavbarLink

- link text
- link URL

### PropertiesContainer

- [[#PropertiesGrid]]
- [[#PropertiesFilter]]

### PropertiesFilter

- [[#PropertySearchbar]]
- [[#PropertyFilterOption]]

### PropertySearchbar

- search text
- searchbar input
- execute search button

Will call the endpoint for `GET /properties`, adding a query string based on the
user's search content.

### PropertyFilterOption

Needs to support the following:
- For listing type (rent / sale) will use radio button.
- For city, will use free-form text field.
- For price range, will use a range slider or 2 separate inputs for min price &
max price.
- For features will add a dropdown list.
  - Need to allow for multiple features to be selected / deleted.
- For tags, will use free form text.
  - Need to allow for multiple tags to be selected / deleted.
- Potentially also a dropdown list to filter by agency.
  - Need to allow for multiple agencies to be selected / deleted.

Because of the great variety of input fields and their effects on the query,
there might not be a good way to standardize this as a component.

### PropertiesGrid

- [[#PropertyCard]]

### PropertyCard

- photo (property.photos)
- title (property.title)
- price (property.price)
- area (property.area)
- city / district (property.city)
- tags (property.tags)
- features (property.features)

### PropertyGallery

- photos (property.photos)

### Hero

- image (agency.logo)
- primary text (agency.name)
- secondary text (agency.tagline)

Idea for this is the company's name, followed by tagline. 
The image is either the entire background or it's a two-column split with text
on the left and image on the right.

## Authorization

Authorization will be basic auth to keep things straightforward.

## Endpoints

All of the below endpoints are prefixed with an `/api/v1`. 

| HTTP Method & Path      | Protected (Requires login) | Response Code & Content                               | Description                                                            |
| ----------------------- | -------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------- |
| GET /agencies/{id}      | No                         | 200<br>Single agency's data                           | Fetches information about a given agency (also fetches its properties) |
| POST /agencies          | Yes                        | 201                                                   | Create an agency                                                       |
| PATCH /agencies/{id}    | Yes                        | 202                                                   | Updates an agency                                                      |
| DELETE /agencies/{id}   | Yes                        | 204<br>                                               | Deletes an agency                                                      |
| GET /properties         | No                         | 200<br>A list of properties matching query parameters |                                                                        |
| GET /properties/{id}    | No                         | 200<br>A single property's details                    |                                                                        |
| POST /properties        | Yes                        | 201                                                   | Create a property                                                      |
| PATCH /properties/{id}  | Yes                        | 202                                                   | Updates a property                                                     |
| DELETE /properties/{id} | Yes                        | 204                                                   | Deletes a property                                                     |
| POST /accounts/login    |                            | 202                                                   | Logs an agency admin in                                                |
| POST /accounts/signup   |                            | 201                                                   | Creates an agency admin                                                |

## Future Feature Roadmap

- Allowing multiple agents per Agency (with supported RBAC)
- Change password / forgot password functionality
