# Craft Village Map -- Business and Functional Specification

**Module:** Craft Village Map\
**Document Type:** Business Requirement & Functional Specification\
**Scope:** Interactive map of traditional Vietnamese craft villages\
**Primary Actors:** Visitor / Member\
**Related Feedback:** The map should support zooming and filtering by
geographical area (for example, province/city or district-level areas
where applicable). After a user selects an area, the system displays map
markers (nodes) for craft villages located within that area. Google Maps
API may be integrated to display the map, identify geographic locations,
and provide directions between destinations.

------------------------------------------------------------------------

## 1. Overview

### 1.1 Business Context

The platform helps users discover and explore traditional Vietnamese
craft villages. Users need a convenient way to understand where craft
villages are located and identify villages within a geographical area.

The Craft Village Map provides an interactive map of Vietnam. Users can
explore the map by region, zoom into a specific area, and filter craft
villages by administrative location. The system displays a marker for
each craft village that matches the selected geographical filters.

When a user selects a marker, the system displays key information about
the corresponding craft village and provides access to its detail page.
Where supported, the system may integrate Google Maps services to
display geographic locations and provide directions.

### 1.2 Business Objectives

-   Help users discover craft villages by geographical location.
-   Provide a visual overview of craft village distribution across
    Vietnam.
-   Allow users to narrow results by region and administrative area.
-   Make it easy to identify and open information about a specific craft
    village.
-   Support navigation to a selected craft village through an external
    map service, where available.
-   Provide a foundation for integration with the AI Trip Planner.

### 1.3 User Story

As a visitor or member, I want to explore a map of Vietnam and filter
craft villages by region and administrative area so that I can easily
find craft villages located in the area I am interested in.

As a visitor or member, I want to select a craft village marker and view
its information and location so that I can decide whether to explore or
visit that village.

As a visitor or member, I want to open directions to a selected craft
village so that I can navigate there more conveniently.

------------------------------------------------------------------------

## 2. Scope

### 2.1 In Scope

This requirement includes:

1.  Displaying an interactive map covering Vietnam.
2.  Organizing craft villages into three broad geographical regions:
    -   Northern Vietnam.
    -   Central Vietnam.
    -   Southern Vietnam.
3.  Allowing users to zoom and pan around the map.
4.  Filtering craft villages by region.
5.  Filtering craft villages by province/city and lower-level
    administrative area when supported by the project's location data.
6.  Displaying map markers for craft villages matching the selected
    filters.
7.  Displaying a craft village information preview when a marker is
    selected.
8.  Navigating from a map marker or preview to the corresponding craft
    village detail page.
9.  Providing an external map/directions action when valid coordinates
    or a usable address are available.
10. Handling empty results, incomplete location data, and map service
    errors.

### 2.2 Out of Scope

Unless separately approved, the following are not part of this
requirement:

-   Creating or editing craft village records from the map interface.
-   Real-time traffic information.
-   Live public transport routing.
-   Booking tours, workshops, or transport.
-   Turn-by-turn navigation implemented inside the project.
-   Automatically generating travel routes that optimize multiple craft
    village visits.
-   Displaying every business, shop, or attraction near a craft village.
-   Providing verified opening status in real time.

These capabilities may be considered in future requirements.

------------------------------------------------------------------------

## 3. Geographical Organization

### 3.1 Main Regions

The map groups craft villages into three broad regions:

  -----------------------------------------------------------------------
  Region ID               Region Name             Description
  ----------------------- ----------------------- -----------------------
  NORTH                   Northern Vietnam        Craft villages located
                                                  in the northern
                                                  geographical region.

  CENTRAL                 Central Vietnam         Craft villages located
                                                  in the central
                                                  geographical region.

  SOUTH                   Southern Vietnam        Craft villages located
                                                  in the southern
                                                  geographical region.
  -----------------------------------------------------------------------

The region assigned to each craft village must come from the project's
location data or an agreed geographical classification. The frontend
should not independently guess a region from a free-text address.

### 3.2 Administrative Filters

Within a selected region, users should be able to narrow the results by
administrative area.

Proposed filter hierarchy:

1.  Region.
2.  Province or centrally governed city.
3.  Lower-level administrative area, if supported by the current dataset
    and administrative model.

**Important implementation note:** The administrative hierarchy must
follow the location dataset adopted by the project. Do not hardcode an
outdated province, district, or ward list. If district-level data is not
part of the project's current administrative model, the district filter
should be omitted or treated only as a legacy/search attribute where
appropriate.

### 3.3 Region and Area Selection Behavior

-   When the map is first opened, show the Vietnam overview and the
    craft village markers available to the user.
-   When the user selects a region, focus the map on that region and
    display only craft villages assigned to it.
-   When the user selects a province/city, focus the map on that area
    and display only matching craft villages.
-   When the user selects a lower-level area, if supported, display only
    craft villages within that area.
-   When a filter changes, update the markers and result count.
-   Users should be able to clear a filter and return to a broader view.
-   The map viewport should adjust to the selected region or area
    without hiding matching markers.

------------------------------------------------------------------------

## 4. Functional Requirements

### 4.1 Display the Vietnam Map

**Description**

The system displays an interactive map of Vietnam as the main visual
component of the Craft Village Map feature.

**Expected behavior**

1.  The map is displayed when the user opens the Craft Village Map page.
2.  The initial viewport shows an appropriate overview of Vietnam.
3.  Craft village markers are loaded from the backend.
4.  Users can zoom in, zoom out, and pan around the map.
5.  The map remains usable on supported desktop and mobile screen sizes.
6.  A loading state is displayed while map tiles or marker data are
    being loaded.
7.  A clear error or fallback state is displayed if the map provider
    cannot be loaded.

**Acceptance criteria**

-   [ ] The map page opens successfully.
-   [ ] The initial map view covers Vietnam.
-   [ ] The map supports zooming and panning.
-   [ ] Available craft village markers are displayed.
-   [ ] Loading and error states are handled.
-   [ ] The map layout is usable on supported screen sizes.

### 4.2 Filter by Region

**Description**

Users can select one of the three geographical regions: Northern,
Central, or Southern Vietnam.

**Expected behavior**

1.  Display a region filter control.
2.  Allow the user to select one region at a time, unless the product
    design explicitly supports multi-select.
3.  After a region is selected:
    -   Update the selected region state.
    -   Retrieve or filter craft villages belonging to that region.
    -   Display only matching markers.
    -   Adjust the map viewport to the selected region.
    -   Update the result count, if displayed.
4.  Allow the user to clear the region filter and return to the national
    view.

**Acceptance criteria**

-   [ ] The user can select Northern Vietnam.
-   [ ] The user can select Central Vietnam.
-   [ ] The user can select Southern Vietnam.
-   [ ] Only markers belonging to the selected region are displayed.
-   [ ] The map focuses on the selected region.
-   [ ] Clearing the filter restores the broader map view and results.

### 4.3 Filter by Province / City

**Description**

After selecting a region, users can select a province or centrally
governed city within that region.

**Expected behavior**

1.  The province/city filter is populated according to the selected
    region.
2.  Only valid areas belonging to the selected region are offered.
3.  When a province/city is selected, the map focuses on that area.
4.  The marker layer is updated to show craft villages within the
    selected province/city.
5.  Changing the region resets an incompatible province/city selection.
6.  Clearing the province/city filter returns to the selected region's
    results.

**Acceptance criteria**

-   [ ] The province/city options reflect the selected region.
-   [ ] The user cannot select an area that does not belong to the
    selected region.
-   [ ] Selecting a province/city updates the markers.
-   [ ] The map focuses on the selected area.
-   [ ] Changing or clearing parent filters updates dependent filters
    correctly.

### 4.4 Filter by Lower-Level Administrative Area

**Description**

Where the project's approved location dataset supports it, users can
further filter craft villages by a lower-level administrative area, such
as a district-level area in a legacy dataset or another configured
subdivision.

**Expected behavior**

1.  Show this filter only when supported by the current administrative
    data model.
2.  Populate options based on the selected province/city.
3.  Show only craft villages assigned to the selected area.
4.  Reset the lower-level filter when its parent area changes.
5.  Do not display fabricated or obsolete administrative options.

**Acceptance criteria**

-   [ ] The lower-level filter is shown only when supported.
-   [ ] Options are scoped to the selected parent area.
-   [ ] Selecting an area updates the marker results.
-   [ ] Parent filter changes reset incompatible child selections.

### 4.5 Display Craft Village Markers (Map Nodes)

**Description**

The system displays a marker (node) for each craft village that matches
the current filters and has valid geographic coordinates.

**Expected behavior**

1.  Each eligible craft village is represented by a marker on the map.
2.  Marker positions use the craft village's stored latitude and
    longitude.
3.  Markers are updated when filters change.
4.  Markers outside the selected geographical area are not displayed.
5.  Markers with missing or invalid coordinates are not placed at
    arbitrary positions.
6.  If several craft villages are located close together, the map may
    use marker clustering to improve readability at lower zoom levels.
7.  When a cluster is selected, the map zooms in or presents the grouped
    markers, depending on the map provider's supported behavior.

**Marker data**

  -----------------------------------------------------------------------
  Field                   Description             Required for Marker
  ----------------------- ----------------------- -----------------------
  Craft Village ID        Unique identifier of    Yes
                          the craft village       

  Craft Village Name      Display name            Yes

  Latitude                Geographic latitude     Yes

  Longitude               Geographic longitude    Yes

  Province / City ID      Administrative area     Recommended
                          association             

  Region ID               Geographical region     Recommended
                          association             

  Detail Page Reference   Route or identifier for Recommended
                          the detail page         
  -----------------------------------------------------------------------

**Acceptance criteria**

-   [ ] Each eligible craft village with valid coordinates has a marker.
-   [ ] Marker locations use stored coordinates.
-   [ ] Marker results reflect active filters.
-   [ ] Records with invalid coordinates are not placed incorrectly.
-   [ ] Marker clustering is used if required for map readability and
    supported by the selected provider.

### 4.6 Select a Marker and View Craft Village Information

**Description**

When a user selects a craft village marker, the system displays a
preview of that craft village.

**Expected behavior**

1.  The user selects a marker.
2.  The system identifies the corresponding craft village record.
3.  A map popup, information card, or side panel is displayed.
4.  The preview shows available information, such as:
    -   Craft village name.
    -   Short description.
    -   Province/city and address.
    -   Main traditional product or craft.
    -   Thumbnail image, if available.
    -   A button or link to view full details.
5.  Selecting the detail action opens the correct craft village detail
    page.
6.  Closing the preview returns the user to the map without losing the
    active filters.

**Acceptance criteria**

-   [ ] Selecting a marker opens the correct craft village preview.
-   [ ] The preview displays information belonging to the selected
    record.
-   [ ] Missing optional fields are handled gracefully.
-   [ ] The detail link opens the correct craft village page.
-   [ ] Closing the preview preserves the current map filters.

### 4.7 Search for a Craft Village

**Description**

If included in the approved UI, users can search for a craft village by
name.

**Expected behavior**

1.  The user enters a craft village name or keyword.
2.  The system searches available craft village records.
3.  Search results respect active geographical filters, unless the user
    explicitly clears them.
4.  Selecting a result focuses the map on the matching marker and opens
    its preview.
5.  If no result is found, display an appropriate empty state.

**Acceptance criteria**

-   [ ] The user can search by craft village name.
-   [ ] Search results are consistent with the active filters.
-   [ ] Selecting a result focuses the corresponding marker.
-   [ ] No-result searches are handled clearly.

*Note: Search is an optional enhancement unless it is included in the
approved requirement or UI design.*

### 4.8 Open Directions with Google Maps or Another Map Provider

**Description**

The system may integrate Google Maps API or another approved map
provider to support geographic display and directions.

**Expected behavior**

1.  The user selects a craft village marker or preview.
2.  The system makes the village's available address and coordinates
    accessible.
3.  The user selects a **"Get Directions"** action.
4.  The system opens the approved map provider or directions interface
    with the craft village as the destination.
5.  If the user's current location is available and permission has been
    granted, it may be used as the origin.
6.  If current location is unavailable or permission is denied, the user
    can use the map provider's own origin selection.
7.  If the craft village has no valid coordinates or usable address, the
    directions action is hidden or disabled with an explanatory message.

**Acceptance criteria**

-   [ ] A directions action is available for a craft village with valid
    location data.
-   [ ] The destination passed to the map provider matches the selected
    craft village.
-   [ ] The system does not require current-location permission just to
    browse the craft village map.
-   [ ] Denied location permission does not break the map.
-   [ ] Missing destination data is handled safely.

**Integration note**

Google Maps integration may involve different services, such as Maps
JavaScript API for web map display, Maps SDK for mobile map display,
Places services for place lookup, or a Maps URL for opening directions.
The team must select the services that match the project's frontend
platforms and licensing/billing requirements. Do not assume that one API
key or one endpoint covers every use case.

------------------------------------------------------------------------

## 5. Main User Flows

### 5.1 Explore Craft Villages by Region

1.  The user opens the Craft Village Map page.
2.  The system displays the Vietnam map and available markers.
3.  The user selects Northern, Central, or Southern Vietnam.
4.  The system filters craft village records by the selected region.
5.  The map focuses on the selected region.
6.  The system displays matching markers.
7.  The user selects a marker to view the craft village preview.

### 5.2 Filter by Province / City

1.  The user opens the region filter.
2.  The user selects a region.
3.  The system loads the province/city options for that region.
4.  The user selects a province/city.
5.  The system filters the craft village records.
6.  The map focuses on the selected area.
7.  The user selects a marker to view its information.

### 5.3 Open Craft Village Details

1.  The user selects a marker.
2.  The system displays a preview card or popup.
3.  The user selects **"View Details"**.
4.  The system navigates to the corresponding craft village detail page.

### 5.4 Get Directions

1.  The user selects a craft village marker.
2.  The system displays the craft village preview.
3.  The user selects **"Get Directions"**.
4.  The system opens the approved map provider with the selected craft
    village as the destination.
5.  The user completes route planning in that provider.

------------------------------------------------------------------------

## 6. Business Rules

  -----------------------------------------------------------------------
  Rule ID                             Business Rule
  ----------------------------------- -----------------------------------
  BR_MAP_01                           Every displayed marker must
                                      represent a valid craft village
                                      record.

  BR_MAP_02                           A marker must use the geographic
                                      coordinates associated with its
                                      craft village record.

  BR_MAP_03                           The map must support the three main
                                      regions: Northern, Central, and
                                      Southern Vietnam.

  BR_MAP_04                           Selecting a region must restrict
                                      the displayed craft villages to
                                      that region.

  BR_MAP_05                           Province/city options must belong
                                      to the currently selected region.

  BR_MAP_06                           Lower-level administrative filters
                                      must follow the project's approved
                                      and current location dataset.

  BR_MAP_07                           Changing a parent geographical
                                      filter must reset incompatible
                                      child filters.

  BR_MAP_08                           The map must display only markers
                                      matching the active filters.

  BR_MAP_09                           A craft village with missing or
                                      invalid coordinates must not be
                                      displayed at an arbitrary map
                                      location.

  BR_MAP_10                           Selecting a marker must display
                                      information for the corresponding
                                      craft village record only.

  BR_MAP_11                           The detail link must navigate to
                                      the correct craft village detail
                                      page.

  BR_MAP_12                           Directions must use the selected
                                      craft village as the destination.

  BR_MAP_13                           Current-location permission must be
                                      optional for browsing the map.

  BR_MAP_14                           If no craft villages match the
                                      selected filters, the system must
                                      display an empty state.

  BR_MAP_15                           The map must preserve active
                                      filters when the user closes a
                                      marker preview.

  BR_MAP_16                           Region and administrative-area
                                      classification must be maintained
                                      consistently in the backend data.
  -----------------------------------------------------------------------
