# Business Requirements Specification 1.0
## Business Website Document - Published March 4, 2023
## List of Figures
Figure 1.1 - Business Overview Diagram


Figure 1.2 - Business Structure


## Table of Contents
1. Introduction
    1. Business purpose
    2. Business scope
    3. Business overview
    4. Definitions
    5. Major stakeholders
2. References
3. Business management requirements
    1. Business environment
    2. Mission, goals, and objectives
    3. Business model
    4. Information environment 
4. Business operational requirements
    1. Business processes
    2. Business operational policies and rules
    3. Business operational constraints
    4. Business operational modes
    5. Business operational quality
    6. Business structure
5. Preliminary operational concept of proposed system
    1. Preliminary operational concept 
    2. Preliminary operational scenarios
6. Other preliminary life-cycle concepts
    1. Preliminary acquisition concept
    2. Preliminary deployment concept
    3. Preliminary support concept
    4. Preliminary retirement concept
7. Project Constraints
8. Appendix
    1. Acronyms and abbreviations


# Introduction
## Business purpose
The purpose of the business is to develop paid games for all stakeholders to enjoy.

## Business scope
This business operates within the video game development field. The business will sell its products on a third party video game marketplace. The system will contribute to meeting business objectives by providing an information hub for the business.

## Business overview
With the developer serving as the central unit for the business, there are many external entities involved in the business process. The developer will work with external artists and musicians to create the fully-featured video game which will be released on a video game marketplace.


![Image](https://github.com/Requirement-Engineering-Project/cen3073/blob/main/images/Business%20Organization.png?raw=true)

Figure 1.1 (Business Overview Diagram)

## Major stakeholders
The major stakeholders are customers, the video game development team (musicians, artists, developers), and the game publisher.

Customers influence the organization and business by providing feedback. 

The video game development team interacts with the business by providing value. 

The game publisher influences the business by helping to guide the development team. 

## References
[IEEE 29148-2018](https://standards.ieee.org/ieee/29148/6937/) Sections 8.2, 9.2, 9.3


# Business management requirements
## Business environment

For the business environment, global events can influence the business. New video game engines can influence the business by providing new options for developers to choose from. As a public business, ADA requirements must be met to provide users with disabilities equal access.

## Mission, goals, and objectives

The business mission is to develop video games then publish them onto a video game marketplace (Steam, Good Old Games, or similar). The primary source of business income will be the sale of these video games. 

## Business model

The business model is to develop and sell video games.

## Information environment

For each video game, the video game engine used for development serves as a system constraint.

For storing information, A MS SQL server for both private and public info will be used.

# Business operational requirements
## Business processes
There are two main business processes.

The first is providing users with information about the video game and engines used to develop them. This process starts at the home page and ends when the user navigates to a page that doesn't contain product information.

The second is providing the user with a way to contact the developer. This is done through a form on the "About" page of the website.

## Business operational policies and rules
Each business process will start when the user navigates to an appropriate page and end when the user navigates to a page that is not of the same type.

## Business operational constraints
When navigating through the website, each page should be loaded within 5 seconds.


## Business Operational Modes
When the website is unavailable, business operations cease.

## Business Operational Quality
While the goal of the process is to have the website loaded within 5 seconds, the website can be considered operational if the 5 second limit is exceeded.

## Business structure
The business owner is the video game developer. All responsibilities fall to the business owner. However, video game development often requires more than just source code. To that end, the business owner will work with external entities to complete the product.

![Image](https://github.com/Requirement-Engineering-Project/cen3073/blob/main/images/Business%20Structure.png?raw=true)


Figure 1.2 (Business Structure Diagram)

# Preliminary Operational Concept of Proposed System
## Preliminary Operational Concept
### Operational Policies and Constraints
As a business that is open to the public, this business website must meet ADA requirements. For Member users, a Terms of Service agreement and privacy policy must be developed and adhered to.

### Description of the Proposed System
The proposed system is a website that can serve as an information hub about this game studio. The primary information displayed will be information about the game studio and its games.

### Modes of System Operation
The modes of system operations are operational and maintenance. When the system is available, the mode of operation will be operation and maintenance otherwise.

### User Classes and Other Involved Personnel
There are 2 user classes: User and Maintainer

### Support Environment
Post-project support will be provided at the discretion of the business owner, while support during the development phase will be handled by the development team.

## Preliminary operational scenarios

Users will interact with the system by viewing product information. Maintainers will be able to make changes to the system as well as view all information available to Users, but will not be able to make purchases.
The scenarios are:

1. View products
2. Access video game marketplace page listing
3. Leave feedback
4. Make changes

Users can interact with the system through scenarios 1, 2, and 3.
Maintainers can interact with the system through scenarios 1, 2, and 4.

# Other preliminary life-cycle concepts
## Preliminary acquisition concept
The system solution will be acquired through software development. The requirements will be elicited from the product owner. All design, production, and verification will be done by a team of software developers at a later date.

## Preliminary deployment concept
The system will be validated by the product owner and development team. The system will be delivered through the internet as a website that will be hosted by the product owner.

## Preliminary support concept
After being deployed, the system will be maintained and updated by the product owner. Up until approval by the product owner, the development team will be responsible for building the system and maintaining its releases.

## Preliminary retirement concept
The system will be retired by the product owner through either a removal of the website or disabling the website host.

# Project Constraints
The project will be constrained to a duration of one year, with weekly meetings with the product owner to discuss progress.

# Appendix
## Acronyms and abbreviations
ADA - Americans with Disabilities Act