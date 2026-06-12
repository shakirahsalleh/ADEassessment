By: Nur Shakirah binti Md Salleh

# Assumptions
1. We assume all uploaded files is written in English, using the standard Latin alphabet.
2. We assume all uploaded files is well captured, not blur and can be clearly seen.

# Scope
1. Prototype development uses Google Colaboratory, written in Python.
2. The program uses Gemini 2.5 flash as LLM for text recognition. 
3. Image can be uploaded more than 1 image at a time.
4. The prototype can only extract English language.
5. Upload file in image format only (PNG, JPG, JPEG, WEBP).

# Constraints
1. API usage. Since the prototype uses Google AI Free Trial package, the development and testing token are limited.
2. Only 1 sample image provided. If there is more samples given, we can compare the data extraction results.
3. After a series of attempts, the model tends to get hallucination. The initial word recognition was quite accurate.
4. Word accuracy can gets better if we use the pro version. Since this program uses the free trial, this program uses Gemini 2.5 flash model.
5. Acceptable file types are PNG, JPG, JPEG, WEBP.

# Approach and key design choices; why this over alternatives.
## Approach
1. Isolated Sequential Extraction Pattern with Structural Enforcement.

## Key design choices
1. Strict language variation. Represented by temperature 0.0. Minimize hallucination.
2. Process 1 image at a time. Avoid data bleeding that confuse between image 1 and image 2. Minimize potential error if one of the image is corrupted.
3. Python handles data processing. Example: Eliminate \n for new line. Minimize token processing and ensure the data cleaning process is in-control.
4. Human as checker/validator. As for start, human should monitor the output and ensure it is correctly intepreted before fully automate the whole process.

# JSON output for the provided sample image.
{
    "aircraft_model": "Airbus A320",
    "registration_number": "9M-XX1",
    "departure_airport": "KUL",
    "arrival_airport": "SEN",
    "crew_count": 9,
    "fuel_on_board": "12k",
    "passenger_load": 150,
    "has_defects": true,
    "raw_defect_message": "LEFT FOWL DO 909161 AND 909160 AC BUS POWER CONTROL UNIT BE OFF FROM P5 AND P47 L7 TO BE REPLACED OR REPAIRED"
}

# API sketch: request, response, example JSON.
## Request Specification
HTTP Method: POST
Content-Type: multipart/form-data (Required for uploading binary media files)
Headers: * Authorization: Bearer <JWT_TOKEN> (Standard production security measure)
Body Parameters: Parameter key = files, type = file[] (An array of aircraft journey log images), Data Constraint = Binary (PNG, JPEG, WEBP), Description = One or more images representing the aircraft logs to be processed separately.
    
## Response
Success Status Code: 200 OK
Error Status Codes: * 400 Bad Request (Invalid file extensions or corrupted imagery)
- 401 Unauthorized (Missing or malformed API token keys)
- 500 Internal Server Error (Gemini API pipeline disconnect or schema parsing failures)
Content-Type: application/json

## Example JSON
{
  "status": "success",
  "processed_at": "2026-06-12T01:12:00Z",
  "total_records_processed": 2,
  "data": {
    "flight_log_page1.png": {
      "aircraft_model": "Airbus A320",
      "registration_number": "9M-XX1",
      "departure_airport": "KUL",
      "arrival_airport": "SIN",
      "crew_count": 4,
      "passenger_load": 150,
      "fuel_on_board": "12k",
      "has_defects": true,
      "raw_defect_message": "WAI? SDML DD 244161 AND DD 244162 AC ESS TRANS CONTROL AND AC ESS TRANS PRY SW FAULT C/T TO BE CHECKED OPERATIVE",
      "audit_status": "VERIFIED_PASSED"
    },
    "flight_log_page2.jpg": {
      "aircraft_model": "Airbus A320",
      "registration_number": "9M-XX1",
      "departure_airport": "SIN",
      "arrival_airport": "KUL",
      "crew_count": 4,
      "passenger_load": 138,
      "fuel_on_board": "11.5k",
      "has_defects": false,
      "raw_defect_message": null,
      "audit_status": "VERIFIED_PASSED"
    }
  }
}