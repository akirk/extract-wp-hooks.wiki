
## Abilities: my-apps

- [`my-apps/add-app`](ability-my-apps-add-app)

## Abilities: my-plugin

- [`my-plugin/analyze-text`](ability-my-plugin-analyze-text) Analyzes text and returns a sentiment result.

## action_hook.php

- [`test_action`](test_action)

## block_comment_hook.php

- [`block_comment_hook`](block_comment_hook)

## complex_params.php

- [`complex_hook`](complex_hook) Filter the complex hook with proper parameter documentation.

## complex_params_invalid_comment_position.php

- [`complex_hook_invalid_comment`](complex_hook_invalid_comment)

## deprecated_hooks.php

- [~~`activitypub_followers_post_follow`~~](activitypub_followers_post_follow) **DEPRECATED** Use `activitypub_handled_follow` instead
- [~~`activitypub_rest_following`~~](activitypub_rest_following) **DEPRECATED** Please migrate your Followings to the new internal Following structure.
- [~~`old_legacy_hook`~~](old_legacy_hook) **DEPRECATED**
- [~~`very_old_hook`~~](very_old_hook) **DEPRECATED**

## description_only_docblock_hook.php

- [`description_only_hook`](description_only_hook) A hook with a description but no parameter tags.

## docblock_example_word_only.php

- [`post_content_filter`](post_content_filter) Test hook with Example word only

## docblock_with_example.php

- [`user_data_filter`](user_data_filter) Test hook with example code

## dynamic_hook.php

- [`activitypub_inbox_{$type}`](activitypub_inbox_{$type}) ActivityPub inbox action for specific activity types.

## empty_docblock_hook.php

- [`empty_docblock_hook`](empty_docblock_hook)

## empty_string_param.php

- [`ai_assistant_ability_instructions`](ai_assistant_ability_instructions)

## extra_params_docblock_hook.php

- [`extra_params_hook`](extra_params_hook) A hook with more parameter tags than actual parameters.

## gatherpress.php

- [`gatherpress_pseudopostmetas`](gatherpress_pseudopostmetas) Filters the list of data-names and their respective export- and import-callbacks.

## generic_type_with_space.php

- [`generic_type_with_space_hook`](generic_type_with_space_hook) Filters the AT Tags emitted in the page head.

## malformed_example_hook.php

- [`malformed_example_hook`](malformed_example_hook) A hook with a malformed example.

## missing_params_docblock_hook.php

- [`missing_params_hook`](missing_params_hook) A hook with fewer parameter tags than actual parameters.

## multiline_title_hook.php

- [`multiline_title_hook`](multiline_title_hook) This is the first line of the title.

## multiple_params.php

- [`multi_param_hook`](multi_param_hook)

## multiple_return_tags.php

- [`multiple_return_tags_hook`](multiple_return_tags_hook) Filter with multiple return tags (unusual but should not crash).

## multiple_type_tags.php

- [`multiple_type_tags_hook`](multiple_type_tags_hook) Filter term arguments before creating the term.

## no_title_docblock_hook.php

- [`no_title_hook`](no_title_hook)

## null_param.php

- [`activitypub_pre_get_by_username`](activitypub_pre_get_by_username) Filter the username before we do anything else.

## one_param_action.php

- [`one_param_hook`](one_param_hook)

## simple_filter.php

- [`simple_hook`](simple_hook)

## three_params_action.php

- [`three_param_hook`](three_param_hook)

## two_params.php

- [`two_param_hook`](two_param_hook)

## two_params_action_second_file.php

- [`two_param_action_hook`](two_param_action_hook) Test file with two parameters using do_action

## wp_ability_without_namespace.php

- [`analyze-text`](ability-analyze-text) Analyzes text.

## zero_params.php

- [`zero_param_hook`](zero_param_hook)
