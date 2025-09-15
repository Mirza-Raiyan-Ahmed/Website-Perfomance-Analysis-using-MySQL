Analyzing Website Performance
Website content analysis is a way to understand which pages on your site are most popular with users so you can focus on improving your business. This analysis can help you find the most-viewed and most common entry pages, and then assess how those pages are performing against your business goals.

1. Identifying Top Website Pages
A query was run to identify the top website pages by pageview count before June 9, 2012. The results showed that the /homepage, /products, and /the-original-mr-fuzzy pages had the highest traffic.

Query:

SQL

SELECT
	pageview_url,
	COUNT(DISTINCT website_session_id) AS sessions
FROM website_pageviews
WHERE created_at < '2012-06-09'
GROUP BY 1
ORDER BY 2 DESC
Result:
Homepage, products, and the original Mr. Fuzzy are the most-viewed website pages with the highest traffic.

2. Identifying Top Entry Pages
Analyzing top entry pages helps to find the first page a user sees when they land on your website. The analysis for data before June 12, 2012, showed that the /homepage was the top landing page.

Query:

SQL

WITH first_entry AS (
	SELECT
		website_session_id,
		MIN(website_pageview_id) AS first_pageview
	FROM website_pageviews
	WHERE created_at < '2012-06-12'
	GROUP BY 1
    )
SELECT
	w.pageview_url AS landing_page,
	COUNT(f.website_session_id) AS session_hitting_this_landing_page
FROM first_entry f
	LEFT JOIN website_pageviews w
		ON f.first_pageview = w.website_pageview_id
GROUP BY 1
ORDER BY 1
Result:
The homepage is the top landing page.

3. Calculating Bounce Rate
Bounce rate is a key metric for landing page performance. It's calculated as the total number of one-page visits divided by the total number of entrance visits. A bounce rate analysis for the /home page before June 14, 2012, revealed a rate of 60%, which is considered quite high, especially for paid search traffic.

Query:

SQL

-- Find the first website_pageview_id for relevant session with filter
CREATE TEMPORARY TABLE landing_page_home
SELECT
	p.website_session_id,
	MIN(p.website_pageview_id) AS first_landing_page,
	p.pageview_url AS landing_page
FROM website_pageviews p
	JOIN website_sessions s
		ON s.website_session_id = p.website_session_id
		AND s.created_at < '2012-06-14'
WHERE pageview_url = '/home'
GROUP BY 1;

-- Count page views for each session to identify bounces (website_pageview_id = 1)
CREATE TEMPORARY TABLE bounced_home
SELECT
	l.website_session_id,
	l.landing_page,
	COUNT(p.website_pageview_id) AS count_of_pageview
FROM landing_page_home l
	LEFT JOIN website_pageviews p
		ON l.website_session_id = p.website_session_id
GROUP BY 1,2
HAVING COUNT(p.website_pageview_id) = 1;

-- Summarize by counting total sessions and bounced sessions
SELECT
	COUNT(DISTINCT l.website_session_id) AS total_session,
	COUNT(DISTINCT b.website_session_id) AS bounced_session,
	COUNT(DISTINCT b.website_session_id)/COUNT(DISTINCT l.website_session_id) AS bounce_rate
FROM landing_page_home l
	LEFT JOIN bounced_home b
		ON l.website_session_id = b.website_session_id
GROUP BY l.landing_page;
Result:
The bounce rate for the homepage is 60%.

4. Analyzing Landing Page Tests
To improve performance, a new page, /lander-1, was created and tested against the /home page in an A/B split test for gsearch nonbrand traffic. The test ran between June 19, 2012, and July 28, 2012.

Query:

SQL

-- Find when `/lander-1` was created on the website
SELECT
	MIN(created_at),
	MIN(website_pageview_id) AS lander1_pv
FROM website_pageviews
WHERE pageview_url = '/lander-1';

-- Find the first website_pageview_id for relevant sessions with a filter
CREATE TEMPORARY TABLE landing_page_test
SELECT
	p.website_session_id,
	MIN(p.website_pageview_id) AS first_landing_page,
	p.pageview_url AS landing_page
FROM website_pageviews p
	JOIN website_sessions s
		ON s.website_session_id = p.website_session_id
		AND s.created_at BETWEEN '2012-06-19' AND '2012-07-28'
		AND utm_source = 'gsearch'
		AND utm_campaign ='nonbrand'
		AND p.pageview_url IN ('/home', '/lander-1')
GROUP BY 1, 3;

-- Count page views for each session to identify bounces (website_pageview_id = 1) for each landing page
CREATE TEMPORARY TABLE bounced_test
SELECT
	l.website_session_id,
	l.landing_page,
	COUNT(p.website_pageview_id) AS count_of_page_viewed
FROM landing_page_test l
	LEFT JOIN website_pageviews p
		ON l.website_session_id = p.website_session_id
GROUP BY 1, 2
HAVING COUNT(p.website_pageview_id) = 1;

-- Summarize by counting total sessions and bounced sessions for each landing page
SELECT
	l.landing_page,
	COUNT(DISTINCT l.website_session_id) AS total_session,
	COUNT(DISTINCT b.website_session_id) AS bounced_session,
	COUNT(DISTINCT b.website_session_id)/COUNT(DISTINCT l.website_session_id) AS bounce_rate
FROM landing_page_test l
	LEFT JOIN bounced_test b
		ON l.website_session_id = b.website_session_id
GROUP BY l.landing_page;
Result:
The /lander-1 page has a lower bounce rate than the /home page, indicating that fewer customers bounced on the new page.

5. Landing Page Trend Analysis
A trend analysis of bounce rates was performed for the paid gsearch nonbrand traffic to /home and /lander-1 pages, trended weekly from June 1, 2012, to August 31, 2012.

Query:

SQL

-- Find the first website_pageview_id for relevant sessions, selecting created_at and filtering
CREATE TEMPORARY TABLE landing_page_trend
SELECT
	p.created_at,
	p.website_session_id,
	p.pageview_url AS landing_page,
	MIN(p.website_pageview_id) AS first_landing_page
FROM website_pageviews p
	JOIN website_sessions s
		ON s.website_session_id = p.website_session_id
		AND s.created_at BETWEEN '2012-06-01' AND '2012-08-31'
		AND utm_source = 'gsearch'
		AND utm_campaign ='nonbrand'
		AND p.pageview_url IN ('/home', '/lander-1')
GROUP BY 1, 2, 3;

-- Count page views for each session to identify bounces (website_pageview_id = 1)
CREATE TEMPORARY TABLE bounced_trend
SELECT
	l.website_session_id,
	l.landing_page,
	COUNT(p.website_pageview_id) AS count_of_page_viewed
FROM landing_page_trend l
	LEFT JOIN website_pageviews p
		ON l.website_session_id = p.website_session_id
GROUP BY 1, 2
HAVING COUNT(p.website_pageview_id) = 1;

-- Summarize sessions, bounced sessions, and bounce rate by week
SELECT
	MIN(DATE(l.created_at)) AS week_start,
	COUNT(DISTINCT b.website_session_id)/COUNT(DISTINCT l.website_session_id) AS bounce_rate,
	COUNT(DISTINCT CASE WHEN l.landing_page = '/home' THEN l.website_session_id ELSE NULL END) AS home_sessions,
	COUNT(DISTINCT CASE WHEN l.landing_page = '/lander-1' THEN l.website_session_id ELSE NULL END) AS lander_sessions
FROM landing_page_trend l
	LEFT JOIN bounced_trend b
		ON l.website_session_id = b.website_session_id
GROUP BY WEEK(l.created_at);
Result:
All traffic was directed to /home until June 17, 2012, and then to /lander-1 starting on August 5, 2012. The bounce rate decreased from over 60% to about 50%, showing an improvement in performance.

6. Building Conversion Funnels
Conversion funnel analysis involves understanding how many users move to each step of the conversion process. A conversion funnel for gsearch nonbrand traffic was built from the /lander-1 page to the /thank-you-for-your-order page. The analysis covered data from August 5 to September 5, 2012.

Query:

SQL

-- Select all pageviews for relevant sessions and create a pageview level in a temporary table
CREATE TEMPORARY TABLE pageview_levels
WITH pageviews_cte AS
(
	SELECT
		s.website_session_id,
		p.created_at,
		p.pageview_url,
		CASE WHEN p.pageview_url = '/lander-1' THEN 1 ELSE 0 END AS lander1_p,
		CASE WHEN p.pageview_url = '/products' THEN 1 ELSE 0 END AS product_p,
		CASE WHEN p.pageview_url = '/the-original-mr-fuzzy' THEN 1 ELSE 0 END AS mrfuzzy_p,
		CASE WHEN p.pageview_url = '/cart' THEN 1 ELSE 0 END AS chart_p,
		CASE WHEN p.pageview_url = '/shipping' THEN 1 ELSE 0 END AS shipping_p,
		CASE WHEN p.pageview_url = '/billing' THEN 1 ELSE 0 END AS billing_p,
		CASE WHEN p.pageview_url = '/thank-you-for-your-order' THEN 1 ELSE 0 END AS thankyou_p
	FROM website_sessions s
		LEFT JOIN website_pageviews p
			ON s.website_session_id = p.website_session_id
	WHERE
		p.created_at BETWEEN '2012-08-05' AND '2012-09-05'
		AND s.utm_source = 'gsearch'
		AND s.utm_campaign ='nonbrand'
		AND p.pageview_url IN ('/lander-1', '/products', '/the-original-mr-fuzzy', '/cart', '/shipping', '/billing', '/thank-you-for-your-order')
	ORDER BY 1, 2
)
SELECT
	website_session_id,
	MAX(lander1_p) AS lander1_p,
	MAX(product_p) AS product_p,
	MAX(mrfuzzy_p) AS mrfuzzy_p,
	MAX(chart_p) AS chart_p,
	MAX(shipping_p) AS shipping_p,
	MAX(billing_p) AS billing_p,
	MAX(thankyou_p) AS thankyou_p
FROM pageviews_cte
GROUP BY 1;

-- Aggregate data to assess funnel performance
CREATE TEMPORARY TABLE session_page
SELECT
	COUNT(DISTINCT website_session_id) AS sessions,
	COUNT(DISTINCT CASE WHEN product_p = 1 THEN website_session_id ELSE NULL END) AS to_product,
	COUNT(DISTINCT CASE WHEN mrfuzzy_p = 1 THEN website_session_id ELSE NULL END) AS to_mrfuzzy,
	COUNT(DISTINCT CASE WHEN chart_p = 1 THEN website_session_id ELSE NULL END) AS to_chart,
	COUNT(DISTINCT CASE WHEN shipping_p = 1 THEN website_session_id ELSE NULL END) AS to_shipping,
	COUNT(DISTINCT CASE WHEN billing_p = 1 THEN website_session_id ELSE NULL END) AS to_billing,
	COUNT(DISTINCT CASE WHEN thankyou_p = 1 THEN website_session_id ELSE NULL END) AS to_thankyou
FROM pageview_levels;

-- Aggregate for click rate
SELECT
	to_product / sessions AS lander_click_rate,
	to_mrfuzzy / to_product AS product_click_rate,
	to_chart / to_mrfuzzy AS mrfuzzy_click_rate,
	to_shipping / to_chart AS chart_click_rate,
	to_billing / to_shipping AS shipping_click_rate,
	to_thankyou / to_billing AS billing_click_rate
FROM session_page;
Result:
The /lander-1, /the-original-mr-fuzzy, and /billing pages had the lowest click-through rates.

7. Analyzing Conversion Funnel Test
To improve the conversion rate on the billing page, an A/B test was conducted on a new page, /billing-2. The analysis compared the conversion rate of the original /billing page with the new one.

Query:

SQL

-- Find the first time `/billing-2` was seen
SELECT
	MIN(created_at) AS first_created,
	MIN(website_pageview_id) AS first_pv_id
FROM website_pageviews
WHERE pageview_url = '/billing-2';

-- Select all pageviews for relevant sessions
WITH billing_test AS
(
	SELECT
		s.website_session_id,
		p.pageview_url
	FROM website_sessions s
		LEFT JOIN website_pageviews p
			ON s.website_session_id = p.website_session_id
	WHERE p.website_pageview_id >= 53550
		AND s.created_at < '2012-11-10'
		AND p.pageview_url IN ('/billing', '/billing-2')
)
-- Aggregate and summarize the conversion rate
SELECT
	b.pageview_url AS billing_version,
	COUNT(DISTINCT b.website_session_id) AS sessions,
	COUNT(DISTINCT o.order_id) AS orders,
	COUNT(DISTINCT o.order_id)/COUNT(DISTINCT b.website_session_id) AS session_to_order_rate
FROM billing_test b
	LEFT JOIN orders o
		ON b.website_session_id = o.website_session_id
GROUP BY 1;
Result:
The /billing-2 page had a session-to-order conversion rate of 62%, which was much better than the 46% rate for the original /billing page.
