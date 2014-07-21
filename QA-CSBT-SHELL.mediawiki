{| style="width: 1200px" border="1" cellpadding="1" cellspacing="1"
|-
! scope="col" | Command<br/>
! scope="col" | Description
! scope="col" | Example
! scope="col" | <br/>
|-
| add_cluster
| <div>Adds a cluster to the cluster znode under the CSBT</div><div>Specifying duplicates in peers would consider only unique entries<br/></div>
| 
*hbase> add_cluster NAME=>'cluster1', ADDRESS=>'0.0.0.0:2181:/hbase'

| <br/>
|-
| add_hierarchy
| Adds a hierarchy to the cluster znode under the CSBT
| 
*hbase> add_hierarchy 'cluster1',['A','B']

| <br/>
|-
| create_crosssitetable
| Creates a table in the specified cluster znodes
| 
*&nbsp; hbase> create_crosssitetable 't1', {NAME => 'f1', VERSIONS => 5, LOCATOR=>''}''
*&nbsp; hbase> create_crosssitetable 't1', {NAME => 'f1'}, {NAME => 'f2'}, {NAME => 'f3'}
*&nbsp; hbase> # The above in shorthand would be the following:
*&nbsp; hbase> create_crosssitetable 't1', 'f1', 'f2', 'f3'
*&nbsp; hbase> create_crosssitetable 't1', {NAME => 'f1', VERSIONS => 1, TTL => 2592000, BLOCKCACHE => true}
*&nbsp; hbase> create_crosssitetable 't1', 'f1', {SPLITS => ['10', '20', '30', '40']}
*&nbsp; hbase> create_crosssitetable 't1', 'f1', {SPLITS_FILE => 'splits.txt'}
*&nbsp; hbase> # Optionally pre-split the table into NUMREGIONS, using
*&nbsp; hbase> # SPLITALGO ("HexStringSplit", "UniformSplit" or classname)
*&nbsp; hbase> create_crosssitetable 't1', 'f1', {NUMREGIONS => 15, SPLITALGO => 'HexStringSplit'}
*&nbsp; hbase> create_crosssitetable 't1', 'f1', {LOCATOR => 'org.apache.hadoop.hbase.crosssite.locator.SubstringClusterLocator', LOCATOR_ARGS=>['5','7']}

| <br/>
|-
| crosssite_addpeer
| <div>Adds a cluster to the cluster znode under the CSBT</div><div>Specifying duplicates in peers would consider only unique entries</div>
| 
*hbase> crosssite_addpeer 'cluster1',NAME=>'cluster2',ADDRESS=>'1.1.1.1:2181:/hbase'

| <br/>
|-
| crosssite_delete
| <div>Put a delete cell value at specified table/row/column and optionally</div><div>timestamp coordinates. &nbsp;Deletes must match the deleted cell's</div><div>coordinates exactly. &nbsp;When scanning, a delete cell suppresses older</div><div>versions. To delete a cell from &nbsp;'t1' at row 'r1' under column 'c1'</div><div>marked with the time 'ts1', do:</div>
| 
*&nbsp;hbase> crosssite_delete 't1', 'r1', 'c1', ts1

| <br/>
|-
| crosssite_deletepeers
| <div>Deletes a set of peers associated with the cluster or the entire set of peers associated</div><div>with the cluster when the PEERS are not specified</div><div>Specifying duplicates in peers would consider only unique entries</div>
| 
*hbase> crosssite_deletepeers 'cluster1',PEERS=>['peercluster1','peercluster2']

| <br/>
|-
| crosssite_get
| <div>Get row or cell contents; pass table name, row, and optionally</div><div>a dictionary of column(s), timestamp, timerange and versions. Examples:</div>
| 
*&nbsp; hbase> crosssite_get 't1', 'r1'
*&nbsp; hbase> crosssite_get 't1', 'r1', {TIMERANGE => [ts1, ts2]}
*&nbsp; hbase> crosssite_get 't1', 'r1', {COLUMN => 'c1'}
*&nbsp; hbase> crosssite_get 't1', 'r1', {COLUMN => ['c1', 'c2', 'c3']}
*&nbsp; hbase> crosssite_get 't1', 'r1', {COLUMN => 'c1', TIMESTAMP => ts1}
*&nbsp; hbase> crosssite_get 't1', 'r1', {COLUMN => 'c1', TIMERANGE => [ts1, ts2], VERSIONS => 4}
*&nbsp; hbase> crosssite_get 't1', 'r1', {COLUMN => 'c1', TIMESTAMP => ts1, VERSIONS => 4}
*&nbsp; hbase> crosssite_get 't1', 'r1', {FILTER => "ValueFilter(=, 'binary:abc')"}
*&nbsp; hbase> crosssite_get 't1', 'r1', 'c1'
*&nbsp; hbase> crosssite_get 't1', 'r1', 'c1', 'c2'
*&nbsp; hbase> crosssite_get 't1', 'r1', ['c1', 'c2']

| <br/>
|-
| crosssite_put
| <div>Put a cell 'value' at specified table/row/column and optionally</div><div>timestamp coordinates. &nbsp;To put a cell value into table 't1' at</div><div>row 'r1' under column 'c1' marked with the time 'ts1', do:</div>
| 
*&nbsp; hbase> crosssite_put 't1', 'r1', 'c1', 'value', ts1

| <br/>
|-
| crosssite_scan
| <div>Scan a table; pass table name and optionally a dictionary of scanner</div><div>specifications. &nbsp;Scanner specifications may include one or more of:</div><div>TIMERANGE, FILTER, LIMIT, STARTROW, STOPROW, TIMESTAMP, MAXLENGTH,</div><div>or COLUMNS, CACHE</div><div><br/></div><div>If no columns are specified, all columns will be scanned.</div><div>To scan all members of a column family, leave the qualifier empty as in</div><div>'col_family:'.</div><div><br/></div><div>The filter can be specified in two ways:</div><div>1. Using a filterString - more information on this is available in the</div><div>Filter Language document attached to the HBASE-4176 JIRA</div><div>2. Using the entire package name of the filter.</div><div><br/></div><div><div>For experts, there is an additional option -- CACHE_BLOCKS -- which</div><div>switches block caching for the scanner on (true) or off (false). &nbsp;By</div><div>default it is enabled.</div><div><br/></div><div><div>Also for experts, there is an advanced option -- RAW -- which instructs the</div><div>scanner to return all cells (including delete markers and uncollected deleted</div><div>cells). This option cannot be combined with requesting specific COLUMNS.</div><div>Disabled by default.</div></div></div>
| 
*&nbsp; hbase> crosssite_scan '.META.'
*&nbsp; hbase> crosssite_scan '.META.', {COLUMNS => 'info:regioninfo'}
*&nbsp; hbase> crosssite_scan 't1', {COLUMNS => ['c1', 'c2'], LIMIT => 10, STARTROW => 'xyz'}
*&nbsp; hbase> crosssite_scan 't1', {COLUMNS => ['c1', 'c2'], LIMIT => 10, STARTROW => 'xyz', CLUSTERNAMES => ['cluster1', 'cluster2']}
*&nbsp; hbase> crosssite_scan 't1', {COLUMNS => 'c1', TIMERANGE => [1303668804, 1303668904]}
*&nbsp; hbase> crosssite_scan 't1', {FILTER => "(PrefixFilter ('row2') AND (QualifierFilter (>=, 'binary:xyz'))) AND (TimestampsFilter ( 123, 456))"}
*&nbsp; hbase> crosssite_scan 't1', {FILTER => org.apache.hadoop.hbase.filter.ColumnPaginationFilter.new(1, 0)}



*hbase> crosssite_scan 't1', {COLUMNS => ['c1', 'c2'], CACHE_BLOCKS => false}



*hbase> crosssite_scan 't1', {RAW => true, VERSIONS => 10}

| <br/>
|-
| delete_cluster
| Deletes a cluster to the cluster znode under the CSBT
| 
*&nbsp; hbase> delete_cluster 'cluster1'

| <br/>
|-
| delete_crosssitetable
| Deletes a table in the specified cluster znodes
| 
*hbase> delete_crosssitetable 't1'

| <br/>
|-
| delete_hierarchy
| <div>Deletes an hierarchy under the CSBT</div><div>Specifying duplicates in peers would consider only unique entries</div>
| 
*hbase> delete_hierarchy 'parent'

| <br/>
|-
| disable_crosssitetable
| Disables a table in the specified cluster znodes
| 
*&nbsp;hbase> disable_crosssitetable 't1'

| <br/>
|-
| enable_crosssitetable
| Enables a table in the specified cluster znodes
| 
*hbase> enable_crosssitetable 't1'

| <br/>
|-
| list_childclusters
| List the names of all the child clusters in the hierarchy.&nbsp;
| 
*hbase> list_childclusters 'cluster1'

| <br/>
|-
| list_cluster
| <div>List all tables in hbase. Optional regular expression parameter could&nbsp;<span style="font-size: 12px">be used to filter the output.</span></div>
| 
*&nbsp;hbase> list_cluster

| <br/>
|-
| list_crosssitepeers
| <div>List all tables in hbase. Optional regular expression parameter could&nbsp;<span style="font-size: 12px">be used to filter the output.</span></div>
| 
*hbase> list_crosssitepeers 'cluster1'

| <br/>
|-
| list_crosssitetable
| <div>List all tables in hbase. Optional regular expression parameter could&nbsp;<span style="font-size: 12px">be used to filter the output.</span></div>
| 
*&nbsp; hbase> list_crosssitetable
*&nbsp; hbase> list_crosssitetable 'abc.*'

| <br/>
|-
| list_descendantclusters
| List the names of all the descendant clusters in the hierarchy.
| 
*&nbsp;hbase> list_descendantclusters 'cluster1'

| <br/>
|}