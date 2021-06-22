`PUT studies_production_20210614215132186`
`{`
  `"settings": {`
	`"index": {`
		`"max_ngram_diff": "49",`
		`"number_of_shards": "5",`
		`"blocks": {`
			`"read_only_allow_delete": "false"`
		`},`
		`"max_shingle_diff": "4",`
		`"analysis": {`
			`"filter": {`
				`"searchkick_suggest_shingle": {`
					`"max_shingle_size": "5",`
					`"type": "shingle"`
				`},`
				`"searchkick_edge_ngram": {`
					`"type": "edge_ngram",`
					`"min_gram": "1",`
					`"max_gram": "50"`
				`},`
				`"searchkick_index_shingle": {`
					`"token_separator": "",`
					`"type": "shingle"`
				`},`
				`"searchkick_search_shingle": {`
					`"token_separator": "",`
					`"output_unigrams_if_no_shingles": "true",`
					`"output_unigrams": "false",`
					`"type": "shingle"`
				`},`
				`"searchkick_stemmer": {`
					`"type": "snowball",`
					`"language": "English"`
				`},`
				`"searchkick_ngram": {`
					`"type": "ngram",`
					`"min_gram": "1",`
					`"max_gram": "50"`
				`}`
			`},`
			`"analyzer": {`
				`"searchkick_word_start_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_edge_ngram"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`},`
				`"searchkick_keyword": {`
					`"filter": [`
						`"lowercase"`
					`],`
					`"type": "custom",`
					`"tokenizer": "keyword"`
				`},`
				`"searchkick_text_end_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"reverse",`
						`"searchkick_edge_ngram",`
						`"reverse"`
					`],`
					`"type": "custom",`
					`"tokenizer": "keyword"`
				`},`
				`"searchkick_search2": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_stemmer"`
					`],`
					`"char_filter": [`
						`"ampersand"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`},`
				`"searchkick_word_middle_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_ngram"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`},`
				`"searchkick_search": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_search_shingle",`
						`"searchkick_stemmer"`
					`],`
					`"char_filter": [`
						`"ampersand"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`},`
				`"searchkick_text_start_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_edge_ngram"`
					`],`
					`"type": "custom",`
					`"tokenizer": "keyword"`
				`},`
				`"searchkick_word_end_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"reverse",`
						`"searchkick_edge_ngram",`
						`"reverse"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`},`
				`"searchkick_word_search": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`},`
				`"searchkick_autocomplete_search": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding"`
					`],`
					`"type": "custom",`
					`"tokenizer": "keyword"`
				`},`
				`"searchkick_suggest_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_suggest_shingle"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`},`
				`"searchkick_text_middle_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_ngram"`
					`],`
					`"type": "custom",`
					`"tokenizer": "keyword"`
				`},`
				`"searchkick_index": {`
					`"filter": [`
						`"lowercase",`
						`"asciifolding",`
						`"searchkick_index_shingle",`
						`"searchkick_stemmer"`
					`],`
					`"char_filter": [`
						`"ampersand"`
					`],`
					`"type": "custom",`
					`"tokenizer": "standard"`
				`}`
			`},`
			`"char_filter": {`
				`"ampersand": {`
					`"type": "mapping",`
					`"mappings": [`
						`"&=> and "`
					`]`
				`}`
			`}`
		`}`
	`}`
`},`
`"defaults": {`
	`"index": {`
		`"max_inner_result_window": "100",`
		`"unassigned": {`
			`"node_left": {`
				`"delayed_timeout": "1m"`
			`}`
		`},`
		`"max_terms_count": "65536",`
		`"lifecycle": {`
			`"name": "",`
			`"rollover_alias": "",`
			`"indexing_complete": "false"`
		`},`
		`"routing_partition_size": "1",`
		`"max_docvalue_fields_search": "100",`
		`"merge": {`
			`"scheduler": {`
				`"max_thread_count": "2",`
				`"auto_throttle": "true",`
				`"max_merge_count": "7"`
			`},`
			`"policy": {`
				`"reclaim_deletes_weight": "2.0",`
				`"floor_segment": "2mb",`
				`"max_merge_at_once_explicit": "30",`
				`"max_merge_at_once": "10",`
				`"max_merged_segment": "5gb",`
				`"expunge_deletes_allowed": "10.0",`
				`"segments_per_tier": "10.0",`
				`"deletes_pct_allowed": "33.0"`
			`}`
		`},`
		`"max_refresh_listeners": "1000",`
		`"max_regex_length": "1000",`
		`"load_fixed_bitset_filters_eagerly": "true",`
		`"number_of_routing_shards": "5",`
		`"write": {`
			`"wait_for_active_shards": "1"`
		`},`
		`"mapping": {`
			`"coerce": "false",`
			`"nested_fields": {`
				`"limit": "50"`
			`},`
			`"depth": {`
				`"limit": "20"`
			`},`
			`"ignore_malformed": "false",`
			`"total_fields": {`
				`"limit": “2500"`
			`}`
		`},`
		`"source_only": "false",`
		`"soft_deletes": {`
			`"enabled": "false",`
			`"retention": {`
				`"operations": "0"`
			`},`
			`"retention_lease": {`
				`"period": "12h"`
			`}`
		`},`
		`"max_script_fields": "32",`
		`"query": {`
			`"default_field": [`
				`"*"`
			`],`
			`"parse": {`
				`"allow_unmapped_fields": "true"`
			`}`
		`},`
		`"format": "0",`
		`"frozen": "false",`
		`"sort": {`
			`"missing": [],`
			`"mode": [],`
			`"field": [],`
			`"order": []`
		`},`
		`"priority": "1",`
		`"codec": "default",`
		`"max_rescore_window": "10000",`
		`"max_adjacency_matrix_filters": "100",`
		`"gc_deletes": "60s",`
		`"optimize_auto_generated_id": "true",`
		`"translog": {`
			`"generation_threshold_size": "64mb",`
			`"flush_threshold_size": "512mb",`
			`"sync_interval": "5s",`
			`"retention": {`
				`"size": "512mb",`
				`"age": "12h"`
			`},`
			`"durability": "REQUEST"`
		`},`
		`"auto_expand_replicas": "false",`
		`"mapper": {`
			`"dynamic": "true"`
		`},`
		`"requests": {`
			`"cache": {`
				`"enable": "true"`
			`}`
		`},`
		`"data_path": "",`
		`"highlight": {`
			`"max_analyzed_offset": "-1"`
		`},`
		`"routing": {`
			`"rebalance": {`
				`"enable": "all"`
			`},`
			`"allocation": {`
				`"enable": "all",`
				`"total_shards_per_node": "-1"`
			`}`
		`},`
		`"search": {`
			`"slowlog": {`
				`"level": "TRACE",`
				`"threshold": {`
					`"fetch": {`
						`"warn": "-1",`
						`"trace": "-1",`
						`"debug": "-1",`
						`"info": "-1"`
					`},`
					`"query": {`
						`"warn": "-1",`
						`"trace": "-1",`
						`"debug": "-1",`
						`"info": "-1"`
					`}`
				`}`
			`},`
			`"throttled": "false"`
		`},`
		`"fielddata": {`
			`"cache": "node"`
		`},`
		`"default_pipeline": "_none",`
		`"max_slices_per_scroll": "1024",`
		`"shard": {`
			`"check_on_startup": "false"`
		`},`
		`"xpack": {`
			`"watcher": {`
				`"template": {`
					`"version": ""`
				`}`
			`},`
			`"version": "",`
			`"ccr": {`
				`"following_index": "false"`
			`}`
		`},`
		`"percolator": {`
			`"map_unmapped_fields_as_text": "false",`
			`"map_unmapped_fields_as_string": "false"`
		`},`
		`"allocation": {`
			`"max_retries": "5"`
		`},`
		`"refresh_interval": "1s",`
		`"indexing": {`
			`"slowlog": {`
				`"reformat": "true",`
				`"threshold": {`
					`"index": {`
						`"warn": "-1",`
						`"trace": "-1",`
						`"debug": "-1",`
						`"info": "-1"`
					`}`
				`},`
				`"source": "1000",`
				`"level": "TRACE"`
			`}`
		`},`
		`"compound_format": "0.1",`
		`"blocks": {`
			`"metadata": "false",`
			`"read": "false",`
			`"read_only": "false",`
			`"write": "false"`
		`},`
		`"max_result_window": "10000",`
		`"store": {`
			`"stats_refresh_interval": "10s",`
			`"type": "",`
			`"fs": {`
				`"fs_lock": "native"`
			`},`
			`"preload": []`
		`},`
		`"queries": {`
			`"cache": {`
				`"enabled": "true"`
			`}`
		`},`
		`"ttl": {`
			`"disable_purge": "false"`
		`},`
		`"warmer": {`
			`"enabled": "true"`
		`},`
		`"query_string": {`
			`"lenient": "false"`
		`}`
	`}`
`},`
`"mappings" : {`
      `"study" : {`
        `"dynamic_templates" : [`
          `{`
            `"string_template" : {`
              `"match" : "*",`
              `"match_mapping_type" : "string",`
              `"mapping" : {`
                `"fields" : {`
                  `"analyzed" : {`
                    `"analyzer" : "searchkick_index",`
                    `"index" : true,`
                    `"type" : "text"`
                  `}`
                `},`
                `"ignore_above" : 30000,`
                `"type" : "keyword"`
              `}`
            `}`
          `}`
        `],`
        `"properties" : {`
          `"acronym" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"average_rating" : {`
            `"type" : "float"`
          `},`
          `"baseline_population" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"biospec_description" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"biospec_retention" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"brief_summary" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"brief_title" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"browse_condition_mesh_terms" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"browse_interventions_mesh_terms" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"completion_date" : {`
            `"type" : "date"`
          `},`
          `"completion_date_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"completion_month_year" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"conditions" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"created_at" : {`
            `"type" : "date"`
          `},`
          `"design_outcome_measures" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"detailed_description" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"disposition_first_posted_date" : {`
            `"type" : "date"`
          `},`
          `"disposition_first_posted_date_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"disposition_first_submitted_date" : {`
            `"type" : "date"`
          `},`
          `"disposition_first_submitted_qc_date" : {`
            `"type" : "date"`
          `},`
          `"doc_as_upsert" : {`
            `"type" : "boolean"`
          `},`
          `"enrollment" : {`
            `"type" : "long"`
          `},`
          `"enrollment_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"expanded_access_type_individual" : {`
            `"type" : "boolean"`
          `},`
          `"expanded_access_type_intermediate" : {`
            `"type" : "boolean"`
          `},`
          `"expanded_access_type_treatment" : {`
            `"type" : "boolean"`
          `},`
          `"facility_cities" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"facility_countries" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"facility_names" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"facility_states" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"fm_Mutations Targeted" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"fm_Therapy Line" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"fm_WF_Test" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"fm_tags" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"front_matter_keys" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"has_dmc" : {`
            `"type" : "boolean"`
          `},`
          `"has_expanded_access" : {`
            `"type" : "boolean"`
          `},`
          `"indexed_at" : {`
            `"type" : "date"`
          `},`
          `"interventions" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"interventions_mesh_terms" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"ipd_access_criteria" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"ipd_time_frame" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"ipd_url" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"is_fda_regulated_device" : {`
            `"type" : "boolean"`
          `},`
          `"is_fda_regulated_drug" : {`
            `"type" : "boolean"`
          `},`
          `"is_ppsd" : {`
            `"type" : "boolean"`
          `},`
          `"is_unapproved_device" : {`
            `"type" : "boolean"`
          `},`
          `"is_us_export" : {`
            `"type" : "boolean"`
          `},`
          `"last_known_status" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"last_update_posted_date" : {`
            `"type" : "date"`
          `},`
          `"last_update_posted_date_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"last_update_submitted_date" : {`
            `"type" : "date"`
          `},`
          `"last_update_submitted_qc_date" : {`
            `"type" : "date"`
          `},`
          `"limitations_and_caveats" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"locations" : {`
            `"type" : "geo_point"`
          `},`
          `"nct_id" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"nlm_download_date_description" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"number_of_arms" : {`
            `"type" : "long"`
          `},`
          `"number_of_groups" : {`
            `"type" : "long"`
          `},`
          `"official_title" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"overall_status" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"phase" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"plan_to_share_ipd" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"plan_to_share_ipd_description" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"primary_completion_date" : {`
            `"type" : "date"`
          `},`
          `"primary_completion_date_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"primary_completion_month_year" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"reactions" : {`
            `"type" : "nested"`
          `},`
          `"results_first_posted_date" : {`
            `"type" : "date"`
          `},`
          `"results_first_posted_date_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"results_first_submitted_date" : {`
            `"type" : "date"`
          `},`
          `"results_first_submitted_qc_date" : {`
            `"type" : "date"`
          `},`
          `"reviews" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"reviews_count" : {`
            `"type" : "long"`
          `},`
          `"source" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"sponsors" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"start_date" : {`
            `"type" : "date"`
          `},`
          `"start_date_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"start_month_year" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"study_first_posted_date" : {`
            `"type" : "date"`
          `},`
          `"study_first_posted_date_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"study_first_submitted_date" : {`
            `"type" : "date"`
          `},`
          `"study_first_submitted_qc_date" : {`
            `"type" : "date"`
          `},`
          `"study_type" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"study_views_count" : {`
            `"type" : "long"`
          `},`
          `"target_duration" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"updated_at" : {`
            `"type" : "date"`
          `},`
          `"verification_date" : {`
            `"type" : "date"`
          `},`
          `"verification_month_year" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"why_stopped" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `},`
          `"wiki_page_edits" : {`
            `"type" : "nested",`
            `"properties" : {`
              `"created_at" : {`
                `"type" : "date"`
              `},`
              `"email" : {`
                `"type" : "keyword",`
                `"fields" : {`
                  `"analyzed" : {`
                    `"type" : "text",`
                    `"analyzer" : "searchkick_index"`
                  `}`
                `},`
                `"ignore_above" : 30000`
              `}`
            `}`
          `},`
          `"wiki_text" : {`
            `"type" : "keyword",`
            `"fields" : {`
              `"analyzed" : {`
                `"type" : "text",`
                `"analyzer" : "searchkick_index"`
              `}`
            `},`
            `"ignore_above" : 30000`
          `}`
        `}`
      `}`
    `}`
  `}`
`}`
`}`