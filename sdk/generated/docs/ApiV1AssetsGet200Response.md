# ApiV1AssetsGet200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assets** | **List[object]** |  | [optional] 
**total** | **int** |  | [optional] 

## Example

```python
from bridge_watch_client.models.api_v1_assets_get200_response import ApiV1AssetsGet200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1AssetsGet200Response from a JSON string
api_v1_assets_get200_response_instance = ApiV1AssetsGet200Response.from_json(json)
# print the JSON string representation of the object
print(ApiV1AssetsGet200Response.to_json())

# convert the object into a dict
api_v1_assets_get200_response_dict = api_v1_assets_get200_response_instance.to_dict()
# create an instance of ApiV1AssetsGet200Response from a dict
api_v1_assets_get200_response_from_dict = ApiV1AssetsGet200Response.from_dict(api_v1_assets_get200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


map[string]interface{}`

GetAssets returns the Assets field if non-nil, zero value otherwise.

### GetAssetsOk

`func (o *ApiV1AssetsGet200Response) GetAssetsOk() (*[]map[string]interface{}, bool)`

GetAssetsOk returns a tuple with the Assets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssets

`func (o *ApiV1AssetsGet200Response) SetAssets(v []map[string]interface{})`

SetAssets sets Assets field to given value.

### HasAssets

`func (o *ApiV1AssetsGet200Response) HasAssets() bool`

HasAssets returns a boolean if a field has been set.

### GetTotal

`func (o *ApiV1AssetsGet200Response) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *ApiV1AssetsGet200Response) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *ApiV1AssetsGet200Response) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *ApiV1AssetsGet200Response) HasTotal() bool`

HasTotal returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


