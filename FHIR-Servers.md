* HAPI Server R4
  * https://covid19-under-fhir.smilecdr.com/baseR4/

* Azure FHIR Server
  * http://prototype-erp-fhir.azurewebsites.net/

* HAPI Server DSTU2 - noting it exists, but not yet loaded with samples
  * https://covid19-under-fhir.smilecdr.com/baseDstu2/

> One important note is that all auto-loaded data in the servers above is tagged:
>
>  `_tag=https://github.com/microsoft-healthcare-madison/learning-spike-erp|sample-data`
>
> For all URL hints below, please *also* include the `_tag` filter mentioned above.

* URL hints
  * Search for CDC Measure: 
    * `Measure?url=http://build.fhir.org/ig/AudaciousInquiry/saner-ig/sanerCDC`
    * `Measure?url=http%3A%2F%2Fbuild.fhir.org%2Fig%2FAudaciousInquiry%2Fsaner-ig%2FsanerCDC`

  * Search for CDC MeasureReports:
    * `MeasureReport?measure=http://build.fhir.org/ig/AudaciousInquiry/saner-ig/sanerCDC`
    * `MeasureReport?measure=http%3A%2F%2Fbuild.fhir.org%2Fig%2FAudaciousInquiry%2Fsaner-ig%2FsanerCDC`

  * Search for FEMA Measure
    * `Measure?url=http://build.fhir.org/ig/AudaciousInquiry/saner-ig/sanerFEMA`
    * `Measure?url=http%3A%2F%2Fbuild.fhir.org%2Fig%2FAudaciousInquiry%2Fsaner-ig%2FsanerFEMA`

  * Search for FEMA MeasureReports:
    * `MeasureReport?measure=http://build.fhir.org/ig/AudaciousInquiry/saner-ig/sanerFEMA`
    * `MeasureReport?measure=http%3A%2F%2Fbuild.fhir.org%2Fig%2FAudaciousInquiry%2Fsaner-ig%2FsanerFEMA`
