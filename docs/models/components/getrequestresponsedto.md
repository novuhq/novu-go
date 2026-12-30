# GetRequestResponseDto


## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `Request`                                                                            | [components.RequestLogResponseDto](../../models/components/requestlogresponsedto.md) | :heavy_check_mark:                                                                   | Request details                                                                      |
| `Traces`                                                                             | [][components.TraceResponseDto](../../models/components/traceresponsedto.md)         | :heavy_check_mark:                                                                   | Associated traces                                                                    |
| `Redaction`                                                                          | [*components.RedactionNoteDto](../../models/components/redactionnotedto.md)          | :heavy_minus_sign:                                                                   | Present when values were hidden or filtered.                                         |