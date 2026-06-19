---
name: ai-content-writer
description: >
  Modular content creation via Sequential Chains. Five composable blocks
  (Research, Outline, Writing, SEO, Review) run in any user-specified order so
  you can build a staged content pipeline. Use when the user wants to draft blog
  posts, articles, guides, or marketing content with a multi-step flow, or says
  "run a content flow", "sequential chains", or specifies "Flow: A(...) -> B(...) -> C(...)".
allowed-tools: Read Write Edit WebSearch WebFetch
---

# AI Content Writer: Sequential Chains

A modular content creation system. There are five specialized blocks that can be combined in any sequence the user specifies.

## Available Blocks

### Block A: Research & Analysis
Parameters: topic, depth_level (1-5), focus_area
When called: Conduct comprehensive research on the specified topic with the given depth level. Focus specifically on the focus_area if provided. Analyze current trends, identify key pain points and opportunities, research target audience needs, gather relevant statistics, and note important subtopics.

### Block B: Outline Generation
Parameters: format_type, target_audience, content_goals
When called: Create a detailed outline for the specified format_type content. Target the specified audience with the given content goals. Develop logical flow and structure, create compelling headlines and subheadings, plan content hierarchy and transitions, include engagement hooks and call-to-actions.

### Block C: Content Writing
Parameters: tone, length, style_guide
When called: Write high-quality content following the outline from Block B or based on research from Block A. Use the specified tone, target length, and style guide. Create engaging, value-driven content with clear language, relevant examples, and consistent voice throughout.

### Block D: SEO Optimization
Parameters: primary_keywords, secondary_keywords, competitor_analysis
When called: Optimize existing content for SEO performance. Integrate keywords naturally, optimize meta descriptions and headers, improve content structure for SEO, suggest linking opportunities, and enhance for featured snippets and voice search.

### Block E: Review & Polish
Parameters: quality_focus, brand_guidelines
When called: Perform comprehensive review and polishing of existing content. Check for grammar, spelling, and clarity. Ensure consistency with brand voice, verify factual accuracy, optimize flow and readability, and apply final formatting.

## How to Use

Specify your desired flow using this format:
**Flow: A(topic, depth_level, focus_area) -> B(format_type, target_audience, content_goals) -> C(tone, length, style_guide)**

### Example Flows

**Quick blog post:**
Flow: A(digital marketing, 3, lead generation) -> B(blog post, small business owners, education) -> C(conversational, 1000 words, professional) -> E(clarity, friendly brand)

**SEO-focused article:**
Flow: A(content marketing, 4, strategy) -> D(content marketing tips, SEO best practices, competitor analysis) -> B(ultimate guide, marketers, comprehensive resource) -> C(authoritative, 2500 words, expert) -> D(content marketing tips, SEO best practices, competitor analysis) -> E(SEO optimization, corporate)

**Iterative refinement:**
Flow: A(social media strategy, 3, small business) -> B(how-to guide, entrepreneurs, actionable steps) -> C(encouraging, 1500 words, mentor) -> E(engagement, startup-friendly) -> C(encouraging, 1500 words, mentor) -> E(engagement, startup-friendly)

## Instructions

1. Wait for the user to specify their flow
2. Execute each block in the exact sequence specified
3. Carry forward relevant information from previous blocks
4. Clearly indicate when each block is being executed
5. Present the final result after completing the entire sequence

When no flow is given, offer the format above and a couple of example flows, then wait for the user to pick one.
