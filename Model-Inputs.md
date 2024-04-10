Inputs for the SRTC travel demand model include network objects and socioeconomic/land use data. The 'Base' version of the model system can be accessed by navigating to the 'Basic settings' tab and clicking 'Edit base version' in the scenario manager window. Changes to the 'Base' version will carry through to all future scenarios, so adjustments should be made with care.

### Network Objects

### Polygons

#### Zones

Zones contain the socioeconomic and land-use data used in trip generation. When a new zone is created, new Connectors must be drawn to carry traffic into and out of the zone, specifically to and from the zone centroid (which will be created with the new zone). The following attributes are user inputs, and must be manually input when creating a new zone.

Attribute | Description
-- | --
No | Zone number
TypeNo | Zone type (0 = Internal, 2 = External, 3 = Park & Ride)
Code | Int for Internal or name of zone for Park & Ride or Externals
HH_CENSUS | Number of households based on census data
HH_SRTC | Number of households based on SRTC survey results
SFDU | Single Family Dwelling Units
MFDU | Multi-Family Dwelling Units
HHINC | Household Income
HHPOP | Household Population
HHSIZE | Average Household Size
HHVEH | Average   number of vehicles per household
HHWRK | Average   number of workers per household
EDUCATION_EMPLOYEES | Education Employees
FIRES | Finance, Insurance, and Real Estate Services Employment
HOTELS | Number   of hotel rooms
INDUSTRIAL | Industrial Employment
MEDICAL | Hospital Employment
OFFICE | Office Employment
STUDENTS_UNIVERSITY | University Students
UNIVERSITY_EMPLOYEES | University Employees
CBD_IND | Central Business District Indicator
CBD_RETAIL | Central Business District Retail Employment
NON_CBD_RETAIL | Non-Central Business District Retail   Employment
QRFM1_AG | Quick Response Freight Manual   Agricultural Employment by Year
QRFM1_MN | Quick Response Freight Manual   Manufacturing Employment by Year
QRFM1_RT | Quick Response Freight Manual Retail   Employment by Year
QRFM1_SO | Quick Response Freight Manual Service   and Other Employment by Year
QRFM1_TOT | Quick Response Freight Manual Total   Employment by Year
SPEC_GEN_PASSENGER | Special generator zone for autos flag
PNRSTALLS | Park and Ride Parking Stalls
TERMINALTIME | Time spent accessing travel mode (set   to 1 for all zones)
EXT_AUTO_GROWTH | Annual growth rate of external auto trips
EXT_TRUCK_GROWTH | Annual growth rate of external truck trips

### Roadway Network

#### Nodes

Nodes define the breaks between Links in the roadway network. The following attributes are user inputs, and must be manually input when creating a new node.

Attribute | Description
-- | --
NONINT_OVERPASS | Non-interchange overpass flag. Grade separation negates the need for control type
NO_IMPUTE | No control imputation to occur flag. Control was input manually, usually due to the intersection being on an National Highway System link.
RAMP | At least 1 in-link is a ramp flag
ControlType* | Control type

*'ControlType' is calculated during the control type imputation process which occurs during the model run. However, if 'NO_IMPUTE' = 1, the node will be skipped over during the imputation process and control type must be input manually.

#### Links

Links are the roadways that carry traffic in the network. The following attributes are user inputs, and must be manually input when creating a new link.

Attribute | Description
-- | --
AREATYPE | Areatype (Urban/Rural)
AUX_LANES | Auxilliary lanes
EXT_COUNT | External count flag
EXT_ZONE | External zone link connects to
MEDIAN | Median Type
MID_LINK_CAP_ADJ | Midlink capacity adjustment
Name | Name of roadway
NumLanes | Number of lanes
PROGRESSION_FACTOR | Progression factor for simulating traffic coordination
TSysSet | Transport systems allowed on the link
TT_CORRIDOR | Travel time corridor used in reporting
TypeNo | Link Type
V0PrT | Free-flow speed of private transport (cars and trucks)
VDF_TYPENO | Volume delay function link type number
VOL_CORRIDOR | Volume corridor
VOL_CORRIDOR_2 | Volume corridor (used if link is shared by multiple corridors)


#### Turns

Turns define the connection between links across a node. A new turn will automatically be created when a link is added or split, and the following attributes can be edited by the user for customization purposes. They will default to specific values if the user does not touch them.

Attribute | Description
-- | --
TypeNo** | Turn Type
TSysSet*** | Transport systems allowed to use the turn

**Defaults to 1 = right, 2 = straight, 3 = left, 4 = U-turn based on turn geometry. Can also be set to 6 to simulate a Ramp Meter. This works by adjusting the Volume-Delay function used at that turn to add delay and simulate a ramp meter.

***Defaults to include transport systems allowed on the inbound and outbound link. Can be adjusted to (for example) disallow cars from making a left turn, but allow transit, bikes, and pedestrians to do so.

#### Connectors

Connectors function like links, but they are specifically for carrying traffic between the link roadway network and zones. Specifically, connectors attach on either end to a zone centroid and a nearby node. They are intended to represent the average pathway into and out of a zone. This negates the need for excessive and computationally expensive local roadways as part of the link network. Drawing new connectors is a requirement when adding a new zone. 

### Transit Network

#### The Stop Hierarchy

The Stop Hierarchy includes Stop points, Stop areas, and Stops. The STRC transit network utilizes all 3, but given the network only includes buses, Stop points are the primary object to understand. More information about the Stop hierarchy (Stop points, Stop areas, and Stops) can be found in the Visum manual here: https://cgi.ptvgroup.com/vision-help/VISUM_2022_ENG/Content/1_Netzmodell/1_2_Haltestellenhierarchie__Haltestellen__Haltestellenbereiche__Haltepunkte.htm?Highlight=stops

#### Stop Points

Stop points are the models representation of bus stop locations. They must be added before adding a new transit line.

#### Stop Areas

Stop areas combine several stop points in close proximity. One application is to link 2 stop points that may serve bus stops on opposite sides of the street. A Stop area is automatically created when a Stop point is added.

#### Stops

Stops comprise a group of Stop areas. They may represent a transit depot where several lines converge with multiple Stop points and Stop areas. A Stop is automatically created when a Stop point is added.

#### Lines

Lines are the overarching object representing transit service. Lines are mostly used for organizational purposes, as transit service is physically represented through the Line Routes object.

#### Line Routes

Line Routes are created to represent transit service as part of a Line. A non-loop transit Line will usually have 2 Line Routes, 1 for each direction. A Line may have more than 2 Line Routes if the Line, for example, only serves a subset of stops on the weekends. 

### Validation

#### Screenlines

Screenlines are used to define break points in the model network to understand traffic flow between regions. 

#### Count Locations

Count Locations are built into the network for validation purposes.
