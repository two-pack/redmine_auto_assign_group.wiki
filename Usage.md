Following operations are needed to log in with Administrator.

New Rule
-------------------------------
1. Go to **Administration - Groups**.
2. Select group which you want to add rules.  
   *NOTE: CANNOT create rules for builtin groups.*
3. Go to **Rules** tab.  
   ![New rule](../wiki/images/groups_rules_tab_new_rule.png)
4. Click **New rule**.  
5. Input **Name** and **Rules** and Click **Create** button.  
   ![Input rule](../wiki/images/groups_rules_tab_input_rule.png)
   * You must enter at least one rule.
   * Empty rules are ignored.
   * Rules is expressed by [regular expression for Ruby](https://ruby-doc.org/docs/ruby-doc-bundle/UsersGuide/rg/regexp.html).
6. After that, Added rule in the Rules tab, and the group is assigned when new users are created.  
   ![Rules tab](../wiki/images/groups_rules_tab_rule_exist.png)  
**NOTE: Check to assign group correctly after creating new rules.**

Edit rule
-------------------------------
1. Go to **Rules** tab in **Administration - Groups**.  
2. Click **Name** which you want to edit. You can edit them on next page.

Delete rule
-------------------------------
1. Go to **Rules** tab in **Administration - Groups**.  
2. Click **Delete** which you want to delete.

Change priority
-------------------------------
This plugin matches rules for assigning group in order from the top.
You can change matching priority by following.

1. Go to **Rules** tab in **Administration - Groups**.  
2. Drag and drop **green arrow** which you want to change priority.
