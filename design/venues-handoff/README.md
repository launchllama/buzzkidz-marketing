# Where we buzz: instructions for Tiaan
1 December 2026 · 155 venues · from Hanneke

## What's in this folder
| File | What it is |
|---|---|
| **Where we buzz.html** | The main venues page (/where-we-buzz/). Open it in a browser. Filters, map and cards all work. |
| **venues/** (155 files) | One finished page per venue, e.g. venues/curro-hermanus-preschool.html. Build each one exactly as it looks. |
| **Venues for Webflow.csv** | Every venue, one row each. Import it as the Webflow CMS collection "Venues". |
| **Venues map.html** + **venues-data.js** | The "Our Buzz Reach" map used inside Where we buzz.html. |
| **Website Plan for Tiaan.html** | The updated site map. "Where we buzz" now links to the venue pages. |
| assets/, photos/, fonts/, colors_and_type.css | Images, fonts and colours the pages use. |

## Step by step
1. **Create the CMS collection "Venues"** in Webflow. Import **Venues for Webflow.csv**. Use **Slug** as the Webflow slug. Every column becomes a field. The yes/no columns (Extramural, Independent workshop, Holiday camp, In school, Buzz-in-a-Box) must be **Switch** fields.
2. **Build ONE venue template page** in Webflow (Collection page for "Venues") at **/workshops/venues/[slug]/**. Copy the layout from the files in **venues/**. It has these blocks:
   - Eyebrow, venue name, intro sentence.
   - **Extramural block**: show only when Extramural or Independent workshop is ON. Schedule table (Weekly schedule), the note "When you enquire, we send you all the details straight away, including the venue, the monthly fee and the registration fee." and the red **Enquire or register** button linked to **Enquiry form**.
   - **In-school block**: show only when In school is ON. Grade chips from **In-school grades**. No times. Ends with the link "How we deliver Child Development through the Performing Arts →".
   - **Buzz-in-a-Box block**: show only when Buzz-in-a-Box is ON. Grade chips from **Buzz-in-a-Box grades**.
   - Side panel: "[Name] is administered by" with **Administered by**, **Contact email**, **Contact phone**. Then the map, the **Full address** underneath, then "Open in Google Maps →" linked to **Google Maps link**.
   - The **Page layout** column says which blocks a venue has. Check your template against the matching page in venues/ for each of the 8 layouts in use.
3. **Build the Where we buzz page** from **Where we buzz.html**: banner, "Our Buzz Reach" map, filters (search, province or state, Buzz Kidz franchise / HQ / The Buzz Foundation, service type), then a Collection List of venue cards A to Z, 16 at a time with **Show more venues** and **Show fewer venues**. Each card links to its venue page.
4. **Map pins: see the next section before going live.**
5. **Redirects**: keep old venue URLs working. Old /workshops/venues/[old-name]/ links should redirect to the new slug (add to the redirect map).
6. **Check** 10 venue pages from different layouts against the files in venues/ before launch.

## ⚠ Addresses and map pins must be 100% correct
- The **Full address** column is the address to show. Do not change it.
- Only **27** venues have a pin verified from the school's own GPS (**Pin status = verified**). All others say **CHECK: place from address**.
- For every CHECK venue: place the pin with **Google Maps** (Geocoding or Places API) from the school name + Full address, then confirm the pin sits on the school itself. Save the result in Latitude / Longitude.
- The main map, the map on each venue page, and the "Open in Google Maps" link must all use the **same** location.
- If Google can't find a school exactly, **don't guess**: send the list to Hanneke.

## Rules already applied in the data (please keep)
- CURRO in capitals. "CURRO X Preschool" = Buzz-in-a-Box only; "CURRO X" = also extramural or in-school. CURRO Academy and Meridian names as on Curro's list.
- Never "Regular workshops": always "Independent workshop".
- Extramural and independent workshop enquiries go to the franchise form; everything else to the HQ form.
- "TBC" is real: it means not confirmed yet. Hanneke will update these in Webflow.
- Brand colours only, no navy. "Buzz" as a verb is in italics.
