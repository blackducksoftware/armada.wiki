The sethubs endpoint is for configuring armada with Blackduck instances.  It takes a list of Blackduck instances defined like this:


`type HubList struct {
	Items []Hub
}`

Where a Hub is defined as:

`type Hub struct {
	Host   string,
	Port   int,
	Config *HubConfig,
}`

`type HubConfig struct {
	User                         string,
	Password                     string,
	ClientTimeoutMilliseconds    *int,
	FetchAllProjectsPauseSeconds *int,
}`