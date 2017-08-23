# Basic usage

Markup
```HTML
<section id="kmaps-search" role="search">
  <!-- BEGIN Input section -->
  <section class="input-section" style="display:none">
    <form>
      <div class="search-group"> <!-- typeahead search -->
        <div class="kmap-typeahead-picker">
          <label class="flyout-search-label"><span>Search:</span></label>
          <input autocomplete="off" class="kmap-search-term form-control form-text kmaps-tt-input" id="kmaps-explorer-search-term" name="kmaps-explorer-search-term" placeholder="Enter Search..." type="text" value="" spellcheck="false">
          <span class="icon shanticon-magnify"></span>
          <button type="button" class="btn searchreset" aria-label="Clear search text" style="display: none;"><span class="icon"></span></button>
        </div>
        <!-- END - typeahead search -->
        <div class="form-group">
          <a class="advanced-link toggle-link show-advanced" href="#">
            <span class="icon"></span>Advanced </a>
        </div>
      </div>
      <section class="advanced-view">
        <div class="form-group" id="searchScopeGroup">
          <label><span>Filter:</span> search scope</label>
          <div>
            <label for="search_scope_full_text" class="icheck-label icheck[g9u3l]"><div class="iradio_minimal-red icheck-item icheck[g9u3l]"><input id="search_scope_full_text" name="search[scope]" type="radio" value="full_text" class="icheck-input icheck[g9u3l]"><div class="icheck_line-icon"></div></div>All Text</label>

            <label for="search_scope_name" class="icheck-label icheck[2wyc7]"><div class="iradio_minimal-red icheck-item icheck[2wyc7] checked"><input checked="checked" id="search_scope_name" name="search[scope]" type="radio" value="name" class="icheck-input icheck[2wyc7]"><div class="icheck_line-icon"></div></div>Name</label>
          </div>
          <div>
            <label for="search_match_contains" class="icheck-label icheck[fbvcx]"><div class="iradio_minimal-red icheck-item icheck[fbvcx] checked"><input checked="checked" id="search_match_contains" name="search[match]" type="radio" value="contains" class="icheck-input icheck[fbvcx]"><div class="icheck_line-icon"></div></div>Contains</label>

            <label for="search_match_begins" class="icheck-label icheck[3gvka]"><div class="iradio_minimal-red icheck-item icheck[3gvka]"><input id="search_match_begins" name="search[match]" type="radio" value="begins" class="icheck-input icheck[3gvka]"><div class="icheck_line-icon"></div></div>Starts with</label>

            <label for="search_match_exactly" class="icheck-label icheck[8vj24]"><div class="iradio_minimal-red icheck-item icheck[8vj24]"><input id="search_match_exactly" name="search[match]" type="radio" value="exactly" class="icheck-input icheck[8vj24]"><div class="icheck_line-icon"></div></div>Exactly</label>
          </div>
          <div id="search-note" style='display:none'><p>'Starts with' and 'Exactly' filters are case sensitive</p></div>
          <hr />
          <div id="kmaps-explorer-filter-feature_type"
               class="kmap-filter"
               data-search-filter="feature_type">
            <label><span>Filter:</span> select feature types</label>
            <input id="kmaps-explorer-search-filter-feature_type"
                   class="kmap-search-filter form-control form-text" type="text"
                                                                     data-search-filter="feature_type"
                                                                     placeholder="Filter by feature types">
            <div id="kmaps-explorer-filter-box-feature_type"
                 class="kmap-filter-box"
                 data-search-filter="feature_type" style="display:none"></div>
          </div>
          <div id="kmaps-explorer-filter-associated_subject"
               class="kmap-filter"
               data-search-filter="associated_subject">
            <label><span>Filter:</span> select associated subject</label>
            <input id="kmaps-explorer-search-filter-associated_subject"
                   class="kmap-search-filter form-control form-text" type="text"
                                                                     data-search-filter="associated_subject"
                                                                     placeholder="Filter by associated subject">
            <div id="kmaps-explorer-filter-box-associated_subject"
                 class="kmap-filter-box"
                 data-search-filter="associated_subject" style="display:none"></div>
          </div>
          <hr>
          <div id='goto-fid' class="input-group">
            <input type="text" class="form-control" placeholder="Go to place ID...">
            <span class="input-group-btn">
              <button class="btn btn-default" type="button">Go!</button>
            </span>
          </div><!-- /input-group -->
        </div>
      </section>
    </form>
  </section>
  <!-- END input section -->
  <!-- BEGIN view section -->
  <section class="view-section">
    <ul class="nav nav-tabs">
      <li class="treeview"><a href=".treeview" data-toggle="tab"><span class="icon shanticon-tree"></span>Tree</a></li>
      <li class="listview"><a href=".listview" data-toggle="tab"><span class="icon shanticon-list"></span>Results</a></li>
    </ul>
    <div class="tab-content">
      <div class="treeview tab-pane">
        <div id="tree" class="view-wrap">
        </div>
      </div>
      <div class="listview tab-pane">
        <div class="view-wrap"></div>
      </div>
    </div>
  </section>
</section>
```

```javascript
  $("#kmaps-explorer-search-term").flyoutKmapsTypeahead({
      hostname: "SOLR_URL_TERMS_INDEX",
      hostname_assets: "SOLR_URL_ASSETS_INDEX",
      domain: 'APP_DOMAIN', //[subjects, places, sources, etc.]
      filters_domain: 'FILTER_DOMAIN', //[subjects, places, sources, etc.]
      root_kmap_path: null, //the path to the root node, default null
      features_path: '/features/', //URL path to the features when click
  });
```

# Fly-out plugin options

```javascript
  $("#kmaps-explorer-search-term").flyoutKmapsTypeahead({
      hostname: "SOLR_URL_TERMS_INDEX",
      hostname_assets: "SOLR_URL_ASSETS_INDEX",
      domain: 'APP_DOMAIN', //[subjects, places, sources, etc.]
      filters_domain: 'FILTER_DOMAIN', //[subjects, places, sources, etc.]
      root_kmap_path: null, //the path to the root node, default null
      features_path: '/features/', //URL path to the features when click
      menu: ".listview > .view-wrap", //selector that will contain the suggestions
      filters_class: ".kmap-search-filter", //selector for the filters
      goto_fid_input: "#goto-fid input", //Go to input selector
      goto_fid_button: "#goto-fid button", //Go to button selector
      scope_filter_selector: "input[name='search[scope]']", //Scope filter selector
      match_filter_selector: "input[name='search[match]']", //Match filter selector
      root_kmapid: null, //Root node ID
      ancestors: 'off', //don't display ancestry in search results
      fields: 'ancestors', //get ancestors field for use in popover
      max_terms: 30,
      min_chars: 0, //min_chars to activate suggestion
      pager: 'on', //Result pager
      empty_query: '*:*',
      empty_limit: 30,
      empty_sort: 'header_ssort ASC', // sortable header field
      sort: 'header_ssort ASC', // sort even when there's a search term
      shanti_kmaps_admin_solr_filter_query: '',
      autocomplete_field: 'name_autocomplete',
      prefetch_field: 'feature_types',
      prefetch_filters: ['tree:places', 'ancestor_id_path:13735'],
  });
```