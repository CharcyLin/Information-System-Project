# Information-System-Project
An end-to-end luxury e-commerce platform built with Python/Django. Features behavior-driven recommendation engines, DFA-based content moderation with LeetSpeak normalization, atomic concurrency controls, and WCAG-aligned accessibility (Voice Search &amp; Dynamic I18n).

Demo Video：https://youtu.be/Ci97rd2HT5o?si=bL1kza8rO9ns1Y61

Rafayel & Grace is a multi-brand online luxury jewelry shopping platform designed to simulate a high-end, scalable retail ecosystem. Developed as an Information Systems Engineering capstone project, the system bridges consumer experience with robust administrative operations.

Rather than relying on generic out-of-the-box templates, the platform implements custom back-end algorithmic engines for personalized multi-layer product recommendations**, string-matching content moderation**, database-level concurrency safety, and context-aware accessibility pipelines (multilingual translation & speech recognition).

# System Architecture
The application adopts a decoupled Three-Tier Architecture following Django's Model-View-Template (MVT) design pattern
PRESENTATION LAYER 
• HTML5 / CSS3 / Vanilla JS (ES6+) 
• Bootstrap 5.3 Framework 
• Web Speech API (Voice Search) 
• Dynamic I18n Engine
• High-Contrast Dynamic Theming 
• Responsive View Mode (Grid/List)
BUSINESS LOGIC & APPLICATION LAYER
• Dynamic Recommendation Engines (Time-Decay, Intent, Market Basket) 
• DFA Sensitive Content Filtering + LeetSpeak Normalization 
• Rate Limiting & Concurrency Control (Atomic Transactions / F-Obj) 
• State Machine: Order Processing Lifecycle & UGC Verification 
DATA ACCESS LAYER
• SQLite / Relational RDBMS (ACID Compliant) 
• Historical Price Snapshots & Order Status Audit Trails 
• Media Asset Serialization (Pillow Validation Engine) 


#Key Algorithmic Implementations & Technical Highlights

1. Tri-Engine Recommendation Architecture (`Block S`)
To eliminate the cold-start problem and prevent recommendation loops, three distinct recommendation algorithms were formulated:

Time-Decay Popularity Engine ("Trending Now"): Computes sales aggregation strictly over a rolling 30-day window via `OrderItem` query annotations, ensuring older items do not dominate the storefront. Includes an automated fallback to the latest catalog additions.

Behavior-Based Personalization Engine ("Curated For You"): Extracts user intent from combined historical checkouts and active shopping carts, performing mathematical set operations to dynamically exclude already owned or currently selected product IDs:

Market Basket Co-Occurrence Engine ("Commonly Purchased Together"): Analyzes historical transactional clusters to determine high-probability paired purchases on the product detail page, paired with a two-layer fallback system (same-brand cross-category upselling $\rightarrow$ sitewide random available inventory).
