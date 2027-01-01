# Otto Webmaster Social

Otto Webmaster Social is a Claude plugin for [Otto Webmaster](https://ottowebmaster.com). It helps people create and plan social media content, including captions, carousels, Reels, LinkedIn posts and posting plans that reflect their brand voice.

These skills draft and plan social content. They use the publishing, scheduling and messaging tools when the user asks to post, schedule or reply. The brand voice skill presents a summary of the business's voice and audience in the conversation for later use.

The plugin connects Claude to the hosted [Otto Webmaster service](https://otto.islaintel.com/api/mcp). Users sign in through their browser, and an organization administrator may need to approve the connection. Available features depend on the user's connected accounts, role and subscription.

## Topics covered

The included skills cover brand voice, captions, carousels, cover designs, hooks, LinkedIn posts, post lists, posting plans, Reel scripts, shot lists, natural editing, story sequences, content repurposing and short-video planning.

## What Otto Webmaster can change

This plugin can send information and change data. Its skills share a common set of guidance about user approval, but the hosted connector makes available every tool that the user's plan and role allow.

**The plugin sends the information needed for each request from Claude to the hosted Otto Webmaster service.** That service reads connected marketing accounts and forwards content to the relevant platforms when tools publish, reply, upload or change data.

**All publishing, sending, deleting, spending and access changes happen on the user's connected accounts through the hosted Otto Webmaster service, not on the user's machine.** This plugin does not create or change files on the user's machine, and it does not create background processes or scheduled tasks there.

- **Publishing:** meta_page_create_post and meta_page_update_post publish Facebook text and link posts and edit Facebook post messages immediately. meta_page_publish_photo, meta_page_publish_video, meta_ig_publish_image, meta_ig_publish_carousel and meta_ig_publish_reel publish Facebook and Instagram photos, videos, carousels and Reels after confirmation. otto_post_draft_publish publishes a saved draft after confirmation. linkedin_page_create_post and linkedin_profile_create_post publish LinkedIn posts immediately. gbp_create_local_post and gbp_update_local_post publish and update Google Business Profile posts immediately.
- **Sending messages and moderating comments:** meta_page_reply_comment, meta_ig_reply_comment and linkedin_page_reply_comment post public replies on Facebook, Instagram and LinkedIn immediately. gbp_reply_review publishes replies to Google Business Profile reviews immediately; only workspaces limited to reading and posting are refused this action from chat. meta_page_set_comment_hidden and meta_ig_set_comment_hidden hide or restore comments immediately. meta_page_private_reply_comment and meta_ig_private_reply_comment send one private reply per comment after confirmation. comment_automation_approve_reply sends drafted public or private replies after confirmation. comment_automation_set_rule_status lets an administrator enable a comment rule after confirmation, and an enabled rule can reply later without approval for each reply. There are no tools for sending arbitrary email campaigns or text messages.
- **Websites and forms:** WordPress write tools create and update posts, pages, media, categories, tags and comments on the customer's website. Blog administration tools change publishing volume, request article planning or drafting, edit unpublished articles and record approval decisions; finished articles are published later by Otto Webmaster. shopify_update_product can make a Shopify product active after confirmation. otto_forms_create_hook creates a public form that forwards submissions to a Google Sheet or sends an email to the person who submitted the form. otto_forms_test_submit sends a marked test submission to non-email destinations.
- **Deleting:** Other deletion tools remove Facebook, Instagram and LinkedIn posts and comments, Google Business Profile posts and review replies, Search Console sitemaps and advertising items, and many of them require confirmation. gbp_delete_local_post, for example, requires confirmation. wordpress_trash_post and wordpress_trash_page move WordPress content to the trash immediately without confirmation, and an administrator can permanently delete that content.
- **Spending money:** Advertising tools for Meta, Google, LinkedIn, X and ChatGPT create and change campaigns, ad groups, ads, creatives, budgets, bids and delivery status. New items are usually paused or drafts. Starting delivery or changing a budget typically requires confirmation and can spend or commit money on connected advertising accounts. Commerce tools can also affect spending on services such as Shopify. No tool charges the Otto Webmaster subscription, opens checkout, changes an Otto Webmaster invoice or stores payment cards.
- **Changing access and connections:** otto_connect_link provides a link through which the user can connect Google, Meta, LinkedIn, Shopify and other sources, giving Otto Webmaster access to those accounts. Connecting an AI assistant requires an organization administrator's approval on the Otto Webmaster consent screen. The tools do not disconnect integrations; disconnection is available in Otto Webmaster settings.
- **Scheduled and combined changes:** channel_submit_plan stores a group of proposed social posts, advertisements and website changes for approval in Otto Webmaster, after which the hosted service carries them out, immediately or at a scheduled time. Some workspaces automatically approve qualifying organic social schedules. otto_schedule_cancel and otto_schedule_move propose cancellation or rescheduling, which takes effect only after a person confirms it in Otto Webmaster.

Most changes visible to customers require a reviewer or administrator role, and blog administration requires an administrator role. The Starter plan allows reading data and publishing organic social posts to Facebook, Instagram, LinkedIn and Google Business Profile; other changes require a higher plan. Google Business Profile review replies from chat are refused only on read-and-post-only workspaces. YouTube tools are not available through the hosted connector.

Details about data handling are in the [Otto Webmaster privacy policy](https://ottowebmaster.com/legal/privacy-policy).

## Support and legal

Account questions are handled at otto@islaintel.com. Additional information is available in the [privacy policy](https://ottowebmaster.com/legal/privacy-policy) and the [terms of service](https://ottowebmaster.com/legal/terms).

## Brand

Copyright (c) 2026 IslaIntel LLC (Otto Webmaster). The skills are available under the MIT license. The Otto Webmaster name, logo and mascot are not covered by that license and may not be reused, except for the small "Made with Otto Content Skills" mark that report layouts may include.
