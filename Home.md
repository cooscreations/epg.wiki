# Introduction

The EPG Data Management System (DMS) is designed to help bring multiple spreadsheets together. The head office is in Holland, but we are building this system to support their satellite office in Shenzhen. The office handles part design and revisions, warehousing, supply-chain and small-batch production. The future aim is for Shenzhen Office to also handle large-scale production.

### Quick Facts:
* The system is a hand-crafted PHP / MySQL dynamic web-based system, running on ThemeForest's 'PORTO' admin template.
* The eventual output is responsive (mobile-friendly) HTML & CSS, with JS employed to improve work-flow and UX.
* page_functions.php acts as a builder for the template, so as to re-use code.
* page data can also be found in the `pages` table


**LAST UPDATE: 2016-06-26 - MC**

## Major Push This Week - Product Hierarchy

The major goal this week is to get the newly build product hierarchy implemented, with CRUD capabilities on all tables, and profile pages that help the users to drill down into the data until they arrive at a part

## Secondary Goals

1. Test new search function to ensure that maximum results look awesome
2. Build 'Critical Dimensions' data in to the PARTS module
3. Bill Of Materials (BOM) - this is a document used to outline what parts go into which product