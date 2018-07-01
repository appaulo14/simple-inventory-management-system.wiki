# Available REST Resources

|Verb  | URI Pattern | Description |
|------|-------------|-------------|
|GET   | /products   | List all products |       
|GET   | /products/:id(.:format | Get the info for the product with the specified id. | 
|GET   | /distribution_centers  | List all distribution centers |    
|GET   | /distribution_centers/:id | Get the info for the distribution center with the specified id. | 
|GET   | /distribution_centers/:distribution_center_id/inventory/:id/report(params) | Report displaying the current stock on hand and current pend shipped inventory in csv or json format (specified by 'report' parameter). |  
|GET   | /distribution_centers/:distribution_center_id/inventory | List all inventory  |                                    
|GET   | /distribution_centers/:distribution_center_id/inventory/:id(.:format) |               
|PATCH | /distribution_centers/:distribution_center_id/inventory/:id/add_to_available_amount(.:format) |         
|PATCH | /distribution_centers/:distribution_center_id/inventory/:id/remove_from_available_amount(.:format) |    
|PATCH | /distribution_centers/:distribution_center_id/inventory/:id/reserve(.:format)  |  
|PATCH | /distribution_centers/:distribution_center_id/inventory/:id/move_reserved_back_to_available(.:format) | 
|PATCH | /distribution_centers/:distribution_center_id/inventory/:id/remove_reserved(.:format) |
                                                                                                 

