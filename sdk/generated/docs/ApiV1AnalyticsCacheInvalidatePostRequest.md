# ApiV1AnalyticsCacheInvalidatePostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pattern** | **str** |  | [optional] 

## Example

```python
from bridge_watch_client.models.api_v1_analytics_cache_invalidate_post_request import ApiV1AnalyticsCacheInvalidatePostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1AnalyticsCacheInvalidatePostRequest from a JSON string
api_v1_analytics_cache_invalidate_post_request_instance = ApiV1AnalyticsCacheInvalidatePostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1AnalyticsCacheInvalidatePostRequest.to_json())

# convert the object into a dict
api_v1_analytics_cache_invalidate_post_request_dict = api_v1_analytics_cache_invalidate_post_request_instance.to_dict()
# create an instance of ApiV1AnalyticsCacheInvalidatePostRequest from a dict
api_v1_analytics_cache_invalidate_post_request_from_dict = ApiV1AnalyticsCacheInvalidatePostRequest.from_dict(api_v1_analytics_cache_invalidate_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


non-nil, zero value otherwise.

### GetPatternOk

`func (o *ApiV1AnalyticsCacheInvalidatePostRequest) GetPatternOk() (*string, bool)`

GetPatternOk returns a tuple with the Pattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPattern

`func (o *ApiV1AnalyticsCacheInvalidatePostRequest) SetPattern(v string)`

SetPattern sets Pattern field to given value.

### HasPattern

`func (o *ApiV1AnalyticsCacheInvalidatePostRequest) HasPattern() bool`

HasPattern returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


