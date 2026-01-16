This is a way to do data mining of a JSON file for a hypothetical conference registration data file in JSON format.  The entries have user names and gender but also have
a lot of hierarchical data such as orders, each of which points to a set of orders, each of which say has price and quantity.  The idea is to navigate the JSON
and to extract and compute the relevant fields (for example,the total amount ordered as opposed to which items were ordered) and to put them in a flat data frame
that can then be mined in the usual way by Python/Pandas visualizations and statistical commands
