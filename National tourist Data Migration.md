### National tourist Data Migration:-
# 1.1 source Table :- NewTable (busno and owner details)
insert data into outsourced_owner_details 
SCRIPT:-
INSERT INTO outsourced_owner_details (
    id,
    companyId,
    companyName,
    primaryContactName,
    primaryContactNumber,
    gstPercentage,
    gstNumber,
    panNumber,
    address,
    createdAt,
    updatedAt,
    deletedAt
)
SELECT
    UUID() AS id,
    '1613c82b-c9b3-4403-bc35-e0134d3ce126' AS companyId,
    d.owner AS companyName,
    d.owner AS primaryContactName,
    '0000000000' AS primaryContactNumber,
    NULL AS gstPercentage,
    NULL AS gstNumber,
    NULL AS panNumber,
    NULL AS address,
    NOW() AS createdAt,
    NOW() AS updatedAt,
    NULL AS deletedAt
FROM (
    SELECT DISTINCT
        TRIM(owner) AS owner
    FROM NewTable
    WHERE owner IS NOT NULL
      AND TRIM(owner) <> ''
) d;

## 1.2 source Table :- NewTable (busno and owner details)
insert data into Vehicles table 

SCRIPT:-

INSERT INTO `gaadi-kharcha-dev-db`.Vehicles (
    id,
    status,
    companyId,
    vehicleType,
    acquisitionType,
    vehicleNumber,
    bodyType,
    fuelType,
    seatingCapacity,
    createdAt,
    updatedAt
)
SELECT
    UUID(),
    'Available',
    '1613c82b-c9b3-4403-bc35-e0134d3ce126',
    'BUS',
    'Outsourced',
    d.busno,
    'Sleeper' as bodyType ,
    'DIESEL',
    0,
   NOW(),
   NOW()
FROM (
    SELECT DISTINCT TRIM(busno) AS busno
    FROM NewTable
    WHERE busno IS NOT NULL
      AND TRIM(busno) <> ''
) d;

## 1.3 source Table :- NewTable (busno and owner details)
insert data into vehicle_and_owner_mappings table

SCRIPT:-
INSERT INTO vehicle_and_owner_mappings (
    id,
    vehicleId,
 companyId,
    outsourcedOwnerId,
    createdAt,
    updatedAt
)
SELECT DISTINCT
    UUID(),
    v.id,
    '1613c82b-c9b3-4403-bc35-e0134d3ce126',
    o.id,
    @migration_time,
    @migration_time
FROM NewTable nt
JOIN Vehicles v
  ON TRIM(v.vehicleNumber) = TRIM(nt.busno)
JOIN outsourced_owner_details o
  ON TRIM(o.companyName) = TRIM(nt.owner)
WHERE v.companyId = '1613c82b-c9b3-4403-bc35-e0134d3ce126'
  AND o.companyId = '1613c82b-c9b3-4403-bc35-e0134d3ce126';

### pickup_man_migration table to pickup_mans table
SCRIPT:-
INSERT INTO pickup_mans (
    id,
    companyId,
    name,
    contactNumber,
    commissionType,
    commissionValue,
    location,
    status,
    createdAt,
    updatedAt,
    deletedAt
)
SELECT
    UUID(),
    '1613c82b-c9b3-4403-bc35-e0134d3ce126',
    d.pickupName,
    d.pickupNumber,
    NULL,
    NULL,
    NULL,
    'ACTIVE',
    NOW(),
    NOW(),
    NULL
FROM (
    SELECT DISTINCT
        TRIM(pickupName)   AS pickupName,
        TRIM(pickupNumber) AS pickupNumber
    FROM pickup_man_migration
    WHERE pickupName IS NOT NULL
      AND pickupNumber IS NOT NULL
      AND TRIM(pickupName) <> ''
      AND TRIM(pickupNumber) <> ''
) d;
