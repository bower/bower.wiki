# Ruvixx Select

Displays the selectize input with content loaded from API endpoint.

It should be used for andy selects with dynamic content (loaded from API endpoint) that don't require additional application logic.

API response should have format similar to:

```json
[
  {
    "id": 1,
    "name": "Some item"
  },
  {
    "id": 2,
    "name": "Some other item"
  }
]
```

That is array of elements with `id` and `name` fields. Names of those fields can be customized. Returned JSON can contain other fields.

## Usage

Selecting one item:

```slim
select(
  ruvixx-select="/api/users"
  ng-model="params.search.user_id"
)
```

Selecting multiple items:

```slim
div(
  ruvixx-select="/api/users"
  ng-model="params.search.user_id"
)
```

Advanced usage:

```slim
select(
  ruvixx-select="/api/users"
  ng-model="params.search.user_id"
  placeholder="Select user..."
  value-field="uuid"
  label-field="email"
  sort-field="email"
)
```

## Available parameters:

- `ruvixx-select` - a String, representing API endpoint to fetch elements from. Example: `ruvixx-select="/api/users"`
- `ng-model` - a Binding, standard Angular reference to scope property
- `placeholder` - a String, placeholder to show for empty selection
- `value-field` - a String, the name of the property to use as the "value" when an item is selected, default: `"id"`
- `label-field` - a String, The name of the property to render as an option / item label and sort by, default: `"name"`

## Additional notes

When extending, try to use the same parameter names as in selectize usage section: https://github.com/brianreavis/selectize.js/blob/master/docs/usage.md


# Ruvixx Report

Renders charts using highcharts-ng module.

## Usage

```slim
div(
  ruvixx-report="report" # bind to report structure described below
  ruvixx-report-chart-params="params" # define params variable
)
  .box-header
    h2
      | Some Markup
  .box-content
    .row
      highchart config="params" # pass params variable
```

## Parameters:

- `ruvixx-report` - binding to report of structure presented below
- `ruvixx-report-chart-params` - defines variable managed by RuvixxReport directive that can be passed to highcharts-ng directive (as `config` parameter).

```coffee
report:
  editing: true # Whether automatically load report from server
  name: 'Prepay Usage' # Name of graph
  report_type: 'block_transactions' # Used in API call
  params: # Other params used in API call
    start_date: '2014-01-01'
    end_date: '2014-03-31'
    segment: 'technology'
    entity_id: 1234
  config: # Hash that will be merged with API response (see below)
    options:
      chart:
        type: 'column'
```

## API request

The widget loads report data from following URL:

```
/api/charts/#{report.report_type}?#{$.params(report.params)}
```

The API response should be hash in format compatible with [highcharts-ng](https://github.com/pablojim/highcharts-ng). Two additional fields are possible:

- `entities` - list of entity ids visible in chart (Array<{id,name}>)
- `segments` - available segments to split graph (Array<String>)

Those values are injected into `$scope` when returned from API.

## Notes

Scope highcharts-ng config returned from API to key like "config". API should not return plain config hash, it should be extensible.

# Ruvixx Table

Used for rendering tables with data fetched from API endpoint.

## Usage

```slim
div(
  ng-cloak
  ng-scope
  ng-init="http_params = { page: 1, per_page: 10 }"
  ruvixx-table="/api/tables/entities"
  ruvixx-cache-key="/api/tables/entities/index"
  ruvixx-table-default-params="http_params"
  ruvixx-table-params="params"
  ruvixx-table-response="response"
  ruvixx-table-selected="selected"
  ruvixx-table-download-path="downloadPath"
)
  .some.content.along.the.way
    table.table.table-striped
      thead: tr
        th tb-sortable="name" Name
        th tb-sortable="country_name" Country
        th tb-sortable="technology_name" Technology
      tbody
        tr ng-repeat="entity in response.data"
          td ng-bind="entity.name"
          td ng-bind="entity.country_name"
          td ng-bind="entity.technologies"
```

`ng-cloak` is used to hide table until angular has loaded. `ng-scope` is needed to protect variables defined (`params`, `selected`, `response`) if multiple pages are rendered on same page as well as if turbolinks are used.

`tb-sortable` directive can be added on sortable table headers.

`params` variable can be inspected and changed to implement features like paging or filtering.


## Directive parameters

- `ruvixx-table` - URL from which to query table data
- `ruvixx-cache-key` - String, if defined the API responses will be cached in session storage under this cache key.
- `ruvixx-table-default-params` - the default params table should use (before user changes some param like page, sorting, or filtering). It is the initial value of the `ruvixx-table-params` variable described below.
- `ruvixx-table-params` - a Hash, defines variable that reporesents parameters passed to API endpoint. Parameters can be changed with ng-model binding or other usual ways. Changes in `params` variable are detected and table is reloaded. For example changing `params.page` to `2` will load 2nd page from API by passing `page=2` in query.
- `ruvixx-table-response` - a Hash, defines a variable managed by Ruvixx Table directive that will contain the response returned from server. For example one can use `td ng-repeat="entity in response.data"` to iterate entities returned in API response. `response` variable is reloaded each time `params` variable is changed.
- `ruvixx-table-selected` - in case if table needs to support downloading selected rows in CSV format.  It defines variable passed to `checkbox-all` directive described later.
- `ruvixx-download-path` - defines function that can be called to download selected entities in CSV format (documented later)


## API response

API is queried on URL defined with `ruvixx-table` parameter. The suggested response format is:


```json
{
  "pagination": {
    "count":4,
    "total_count":4,
    "page":1,
    "total_pages":1
  },
  "data": [
    ...
  ]
}
```

Response can be accessed from variable defined with `ruvixx-table-response` directive.

## Adding pagination

You can use standard angular bootstrap pagination, passing variables from `ruvixx-table-response` variable and binding `page` variable from `ruvixx-table-params` variable:

```slim
pagination(
  ng-model="params.page"
  total-items="response.pagination.total_count"
  items-per-page="params.per_page"
  boundary-links="true"
)
```

You can modify per-page count with following markup (TODO: extract to direcrive, it's too long):

```slim
.btn-group.pull-right.pagination
  %w(10 25 50 100 500 100000).each do |c|
    button.btn.btn-default(
      ng-class="{'active':params.per_page == #{c}}"
      ng-click="params.per_page = #{c}"
      class="btn btn-default"
      type="button"
    ) = (c == "100000" ? "All" : c)
```

## Custom filters

For example you want to show only certain elements from table, you can introduce checkbox bound to `params.xxx` property:

input(
  type="checkbox"
  name="ignored"
  ng-model="params.ignored"
  value="1"
)
  | Show ignored

The same way you can filter table elements by some query:


```slim
input.form-control.input-sm.search-query.pull-right(
  ng-model="params.search"
  placeholder="Search by keywords"
)
```

Just remember to implement such functionality also on server side (receive `params[:search]` and filter returned `data` array).


## Adding item selection:

Add `checkbox-all` directive in table header with `checkbox-collection` pointing to `response.data`:


```slim
th
  input checkbox-all="selected" checkbox-collection="response.data"
```

You also need to add individual `checkbox-group` to each row:

```slim
td
  input type="checkbox" checkbox-group="selected" value="{{d.id}}"
```

`selected` variable will contain ids of selected models in rows. You can pass `selected` variable to Ruvixx Table directive by `ruvixx-table-selected` variable to support downloading selected rows in CSV format.


## Downloading in CSV format

Issue download function fetched from 

```slim
a.btn.btn-default.btn-xs<(
  href="{{downloadPath(#{@tradeshow.id}, selected, params)}}"
)
  | Download
```

TODO: change this API


## Notes

For most advanced example of this directive in application see `app/views/tradeshows/show.slim`.