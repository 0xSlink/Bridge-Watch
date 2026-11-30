# ApiV1CacheInvalidatePostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tag** | **str** |  | [optional] 
**key** | **str** |  | [optional] 

## Example

```python
from bridge_watch_client.models.api_v1_cache_invalidate_post_request import ApiV1CacheInvalidatePostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1CacheInvalidatePostRequest from a JSON string
api_v1_cache_invalidate_post_request_instance = ApiV1CacheInvalidatePostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1CacheInvalidatePostRequest.to_json())

# convert the object into a dict
api_v1_cache_invalidate_post_request_dict = api_v1_cache_invalidate_post_request_instance.to_dict()
# create an instance of ApiV1CacheInvalidatePostRequest from a dict
api_v1_cache_invalidate_post_request_from_dict = ApiV1CacheInvalidatePostRequest.from_dict(api_v1_cache_invalidate_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *ApiV1CacheInvalidatePostRequest) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *ApiV1CacheInvalidatePostRequest) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *ApiV1CacheInvalidatePostRequest) HasTag() bool`

HasTag returns a boolean if a field has been set.

### GetKey

`func (o *ApiV1CacheInvalidatePostRequest) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *ApiV1CacheInvalidatePostRequest) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *ApiV1CacheInvalidatePostRequest) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *ApiV1CacheInvalidatePostRequest) HasKey() bool`

HasKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


