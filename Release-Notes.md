## Version 1.5.2

* Replaced EProperties with Apache Commons Configuration

## Version 1.5.1

* CodeTreeHelper fix to methods that get pending ID counts
* ComponentManager: cache: placed size limit and expiration time
* ComponentManager: Ability to populate component cache from catalog
* RequestManager: added a caching mechanism for vulnerabilities (key: requestId)

## Version 1.5.0

* Upgrade to CodeCenter SDK 7.1.2
* Added RequestManager.getVulnerabilitiesByRequestIdRemediationStatus()
* Added ability to access to ReportAPI of the CodeCenter server proxy

## Version 1.4.13

* Expand CodeTreeHelper

## Version 1.4.12

* ApplicationManager: ability to remove an application from the cache.

## Version 1.4.11

* RequestManager.updateRequestVulnerability(): For support of CC prior to CC 7.1.1: Option to: if vuln review status is Unreviewed, set it to null

## Version 1.4.10

* ApplicationManager: Provide a way to fetch all applications in chunks
* *Manager.updateAttributeValues(): take a set of values (was a list).
* CodeCenterComponentManager: Ability to set custom attribute values

## Version 1.4.9

* ProtexComponentManager.getComponentByNameVersion(): Handle "no version" scenario
* RequestManager: add createRequest() and DeleteRequest() methods