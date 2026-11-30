# ApiV1AlertsTestPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule** | **object** |  | 
**metrics** | **object** |  | 

## Example

```python
from bridge_watch_client.models.api_v1_alerts_test_post_request import ApiV1AlertsTestPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1AlertsTestPostRequest from a JSON string
api_v1_alerts_test_post_request_instance = ApiV1AlertsTestPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1AlertsTestPostRequest.to_json())

# convert the object into a dict
api_v1_alerts_test_post_request_dict = api_v1_alerts_test_post_request_instance.to_dict()
# create an instance of ApiV1AlertsTestPostRequest from a dict
api_v1_alerts_test_post_request_from_dict = ApiV1AlertsTestPostRequest.from_dict(api_v1_alerts_test_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


c (o *ApiV1AlertsTestPostRequest) GetRule() map[string]interface{}`

GetRule returns the Rule field if non-nil, zero value otherwise.

### GetRuleOk

`func (o *ApiV1AlertsTestPostRequest) GetRuleOk() (*map[string]interface{}, bool)`

GetRuleOk returns a tuple with the Rule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRule

`func (o *ApiV1AlertsTestPostRequest) SetRule(v map[string]interface{})`

SetRule sets Rule field to given value.


### GetMetrics

`func (o *ApiV1AlertsTestPostRequest) GetMetrics() map[string]interface{}`

GetMetrics returns the Metrics field if non-nil, zero value otherwise.

### GetMetricsOk

`func (o *ApiV1AlertsTestPostRequest) GetMetricsOk() (*map[string]interface{}, bool)`

GetMetricsOk returns a tuple with the Metrics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetrics

`func (o *ApiV1AlertsTestPostRequest) SetMetrics(v map[string]interface{})`

SetMetrics sets Metrics field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


