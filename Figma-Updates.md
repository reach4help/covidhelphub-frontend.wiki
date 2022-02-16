This page details some updates on the [Figma Design](https://www.figma.com/file/PgYaf0sV88x6P9UxoEgXJB/Reach4Help-Organization-Dashboard?node-id=894%3A856), due to new requirements or recently discussions.

# Version 0.1.0

In the simplest form, our application allows an organization to view open requests, assign a volunteer to a request, and close or cancel a request. Hence, for the version 0.1.0 of our app, we will only support these workflows. Other workflows will be prioritized and added after we finish 0.1.0. There is no intention to release version 0.1.0 as MVP - it will only be used as an internal milestone.

Version 0.1.0 is focused on organization workflows, so volunteer and beneficiary workflows are lacking.

## Accounts

* There will only be one account for the organization
* Beneficiaries and volunteers do not have accounts

## Beneficiary

* Beneficiary submits a request by filling out a request form
    * Beneficiary first picks a request category (e.g. grocery delivery) and then is given the corresponding form + a basic information form
    * Beneficiary can only submit one request at a time (e.g. if they want grocery delivery and vaccine help they need to go through the request submission process twice, and fill out two forms)

## Volunteer

* No workflows for volunteers on CHH
* Volunteer data is in CHH (this will be fake data)

## Organization

### Forms

* Organization specifies an information form with basic information needed for each request
* Organization specified a form for each request type (e.g. a grocery delivery request form)

### Programs

* Organization defines programs
    * In volunteer database, volunteers have programs assigned to them
    * In request database, each request is associated with one program
    * The list of programs will be predefined (editing/deleting programs not supported)

### Open Requests

* Under the `Open` section, the organization sees any new requests (i.e. new form submissions)
* Organization selects a volunteer to assign to a request
    * Organization sees a table of volunteers in the program
    * Organization can search/sort volunteers table
    * Volunteer is not emailed when organization assigns them

### In Progress Requests

* Assign a volunteer to an open request moves the request to the in progress section
    * Volunteers accepting/declining request assignment is not supported

### Closed Requests

* Organization can close a in progress request
    * It is assumed the organization knows when the request is closed

### Cancelled Requests

* Organization can cancel open or in progress requests

Matching and scheduled requests will not be supported in 0.1.0.


# Other Design Changes

This is a collection of unscheduled design changes that have been discussed. Suggested changes are still being considered and may require information from the customer.

* When emailing volunteers, organization should be able to search/filter volunteers list so they can email a subset of all volunteers
* When sending a new email, organization should be able to choose between a set of predefined templates, and then edit the email as they wish
* Suggested change: volunteers should not be able to indicate their interest in requests/accept requests via email. Tracking emails is difficult and making someone from the organization read emails is not very efficient. Instead, we can have all volunteers log in and accept requests on CHH
* Suggested change: give volunteers agency to accept requests, instead of having the organization assign them requests. Note that this model may work well for some organizations and not at all for others, so there would probably have to be a setting to allow this or not
* Suggested change: make filters column-level (like excel) instead of having them in a separate panel
* Suggested change: remove pop-ups which are disruptive and do not use space effectively. Instead, use some kind of hideable panel or (if it is necessary for the user to do this task before continuing) use a new page