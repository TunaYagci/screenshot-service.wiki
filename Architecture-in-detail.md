# Architecture (in detail)

## Starting the scan

1. When user makes a POST request to `/scan-service/scan`, `scan-service` initiates a scan by publishing an event, **ScanStartedEvent**.
1. Later on (in the same transaction), **scan-service** publishes n (count of urls) **ScanRequestEvent**, which will be later consumed by `screenshot-consumer`.
1. If there was anything wrong at the point of sending messages at this point (let's say Kafka was down), `scan-service` also publishes **ScanFailedEvent** which means there won't be any results.

## Processing the scan request (capturing screenshot)
1. Every `screenshot-consumer` listens the **ScanRequestEvent**
1. When an event arrives, it tries to make a [RemoteWebDriver](https://github.com/SeleniumHQ/selenium/wiki/RemoteWebDriver) connection to `chrome-service`.
1. Consumer uses [Yandex's ashot](https://github.com/pazone/ashot) plugin to capture a screenshot
1. Then the image is being converted into a byte array and it's sent to an `image-service` (through service discovery)
1. If image is being sent successfully, consumer then publishes a **ScanCompletedEvent**.
1. If things went bad, consumer publishes a **ScanFailedEvent**.

## Persisting the image
1. `image-service` listens API requests through `POST` method.
1. It saves images as **Lob** to postgresql.  _This isn't the best way to store images but it saves the day._
1. After persisting the images, they become available by the API. You need the **scanId** and **subScanId** to get the image. 

## Knowing the scan status
1. It is `status-service`s responsibility to listen status events and update its **view**.  
_This is normally a CQRS anti-pattern but sufficient for a small project. Normally the C (command) and R (read) must be segregated, this is usually as different microservices._
1. `status-service` listens:  
* ScanStartedEvent
* ScanCompletedEvent
* ScanFailedEvent
1. By listening to these statuses, it updates the scan's overall status and makes results available to the API.