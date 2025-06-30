# Ride Sharing App - Technical Documentation

## Overview
This documentation covers the technical implementation of Sprints 1-2 for a ride-sharing application built with Laravel backend and mobile frontend integration.

## Table of Contents
1. [Authentication System](#authentication-system)
2. [User Management](#user-management)
3. [Driver Management](#driver-management)
4. [Ride Management](#ride-management)
5. [Admin Panel](#admin-panel)
6. [API Endpoints Reference](#api-endpoints-reference)
7. [Database Models](#database-models)

---

## Authentication System

### Purpose
Handles user registration, login, and session management for riders, drivers, and admins using Laravel Sanctum for API token authentication.

### Key Features
- User registration with role assignment
- Token-based authentication
- Secure logout with token revocation

### API Endpoints
```
POST /api/register
POST /api/login
POST /api/logout (protected)
GET /api/user (protected)
```

### Implementation Details
- **Controller**: `AuthController`
- **Authentication**: Laravel Sanctum
- **Validation**: Email uniqueness, password requirements
- **Response**: JSON with user data and access token

### Request/Response Examples
```json
// Registration Request
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "password_confirmation": "password123"
}

// Login Response
{
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "token": "1|abc123..."
}
```

---

## User Management

### Purpose
Manages user profiles, trip history, and saved locations for riders.

### Key Features
- Profile updates (name, email, phone)
- Trip history viewing
- Saved locations management

### API Endpoints
```
PUT /api/user/update
GET /api/user/trips
GET /api/user/saved-locations
POST /api/user/saved-locations
PUT /api/user/saved-locations/{id}
```

### Business Logic
- Email and phone number uniqueness validation
- Secure profile updates with authentication checks
- Location management for frequent destinations

### Data Models
- **User**: Core user information
- **SavedLocation**: User's frequently used addresses
- **Trip History**: Completed rides for users

---

## Driver Management

### Purpose
Comprehensive driver onboarding, verification, and operational management system.

### Key Features
1. **Document Upload & Verification**
   - ID document upload
   - Driver's license upload
   - Document validation and storage
   
2. **Location Tracking**
   - Real-time location updates
   - Online/offline status management
   
3. **Ride Request Management**
   - View available ride requests
   - Accept/reject rides
   - Ride assignment logic

### API Endpoints
```
PUT /api/driver/update
POST /api/driver/update-location
GET /api/driver/documents
POST /api/driver/upload-document
POST /api/driver/submit-verification
GET /api/driver/requested-rides
POST /api/driver/go-offline
GET /api/rides/{id}/driver-location
```

### Document Upload Flow
1. Driver uploads ID and license documents
2. Files stored in `storage/app/public/driver_documents/{user_id}/`
3. Profile updated with document paths
4. Driver can submit for verification
5. Status changes to "pending" (driver_status_id = 2)

### Location Management
- Drivers update GPS coordinates in real-time
- Online status tracked for ride matching
- Location used for proximity-based ride assignment

### Ride Request System
- Drivers see rides assigned to them or unassigned rides
- Rejected rides tracked to prevent re-assignment
- Distance-based filtering for relevant requests

---

## Ride Management

### Purpose
Core ride booking, matching, and lifecycle management system.

### Key Features
1. **Ride Creation**
   - Pickup/dropoff location validation
   - Driver matching with proximity search
   - Fare calculation
   
2. **Driver Assignment**
   - Radius-based driver search (1km initial, expandable)
   - Automatic assignment to closest available driver
   - Fallback search up to user-defined radius
   
3. **Ride Lifecycle**
   - Request → Accepted → In Progress → Completed/Cancelled
   - Real-time status updates
   - Rejection handling with reassignment

### API Endpoints
```
POST /api/rides/request
POST /api/rides/cancel
POST /api/rides/{id}/accept
POST /api/rides/{id}/reject
GET /api/rides/{id}
```

### Driver Matching Algorithm
```php
// 1. Start with 1km radius search
$drivers = $matcher->findNearbyDrivers($lat, $lng, 1);

// 2. Expand search if no drivers found
if ($drivers->isEmpty()) {
    for ($radius = 2; $radius <= $maxUserRadius; $radius++) {
        $drivers = $matcher->findNearbyDrivers($lat, $lng, $radius);
        if ($drivers->isNotEmpty()) break;
    }
}

// 3. Assign to closest driver
$ride->assigned_driver_id = $drivers->first()->id;
```

### Ride Status Flow
1. **Requested** (status_id: 1) - Initial state
2. **Accepted** (status_id: 2) - Driver accepts
3. **In Progress** - Driver starts trip
4. **Completed** - Trip finished
5. **Cancelled** (status_id: 6) - User or system cancellation

### Rejection System
- Drivers can reject assigned rides
- Rejections stored in `ride_rejections` table
- Rejected drivers excluded from future assignments for same ride
- Ride becomes available to other nearby drivers

---

## Admin Panel

### Purpose
Administrative interface for managing drivers, monitoring rides, and system oversight.

### Key Features
1. **Driver Verification**
   - Review uploaded documents
   - Approve/reject driver applications
   - Status management
   
2. **User Management**
   - View all users
   - User activity monitoring
   
3. **Ride Monitoring**
   - View active ride requests
   - System health monitoring

### Test Scenarios Coverage
Based on the test scenarios shown:
- **Sprint 1**: Registration, Login, Profile Setup, Driver Onboarding, Admin Review
- **Sprint 2**: Ride Requests, Driver Operations, Real-time Matching

---

## API Endpoints Reference

### Authentication
| Method | Endpoint | Purpose | Auth Required |
|--------|----------|---------|---------------|
| POST | `/api/register` | User registration | No |
| POST | `/api/login` | User login | No |
| POST | `/api/logout` | User logout | Yes |
| GET | `/api/user` | Get current user | Yes |

### User Management
| Method | Endpoint | Purpose | Auth Required |
|--------|----------|---------|---------------|
| PUT | `/api/user/update` | Update profile | Yes |
| GET | `/api/user/trips` | Get trip history | Yes |
| GET | `/api/user/saved-locations` | Get saved locations | Yes |
| POST | `/api/user/saved-locations` | Add saved location | Yes |

### Driver Operations
| Method | Endpoint | Purpose | Auth Required |
|--------|----------|---------|---------------|
| POST | `/api/driver/update-location` | Update GPS location | Yes |
| GET | `/api/driver/documents` | Get uploaded documents | Yes |
| POST | `/api/driver/upload-document` | Upload verification docs | Yes |
| POST | `/api/driver/submit-verification` | Submit for approval | Yes |
| GET | `/api/driver/requested-rides` | Get available rides | Yes |

### Ride Management
| Method | Endpoint | Purpose | Auth Required |
|--------|----------|---------|---------------|
| POST | `/api/rides/request` | Create ride request | Yes |
| POST | `/api/rides/cancel` | Cancel ride | Yes |
| POST | `/api/rides/{id}/accept` | Accept ride (driver) | Yes |
| POST | `/api/rides/{id}/reject` | Reject ride (driver) | Yes |
| GET | `/api/rides/{id}` | Get ride details | Yes |

---

## Database Models

### Core Models
1. **User**
   - Basic user information
   - Relationships: profile, rides, saved_locations

2. **DriverProfile** 
   - Driver-specific data
   - Document paths, location, status
   - Relationships: user, status

3. **Ride**
   - Ride request details
   - Pickup/dropoff coordinates
   - Status, fare, assigned drivers
   - Relationships: user, driver, status

4. **RideRejection**
   - Tracks driver rejections
   - Prevents reassignment to same driver

### Key Relationships
```
User -> DriverProfile (1:1)
User -> Rides (1:many as rider)
User -> Rides (1:many as driver)
Ride -> RideRejections (1:many)
```

---

## Security Considerations

1. **Authentication**: Sanctum tokens with proper middleware
2. **File Upload**: Validation for document types and sizes
3. **Location Privacy**: Secure handling of GPS coordinates
4. **Access Control**: Role-based permissions for drivers/admins
5. **Data Validation**: Input sanitization and validation rules

---

## Development Notes

### File Storage
- Documents stored in `storage/app/public/driver_documents/`
- URL generation for secure file serving
- Cache control headers for document images

### Logging
- Comprehensive logging for ride matching
- Driver activity tracking
- Error monitoring for critical operations

### Performance Considerations
- Database indexing for location queries
- Efficient driver matching algorithms
- Optimized API responses with selective data loading

---

## Future Enhancements
- Real-time notifications using WebSockets
- Payment integration
- Rating and review system
- Advanced route optimization
- Multi-language support