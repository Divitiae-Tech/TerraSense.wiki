<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌱 Terrasense Frontend Documentation</h1>
<p>This document explains the <strong>frontend architecture</strong> of Terrasense, including the <strong>page structure</strong>, <strong>components</strong>, and how <strong>ShadCN UI</strong> is used with the project’s custom <strong>color palette</strong>.</p>
<hr>
<h2>🎨 Design System</h2>
<p>The application uses <strong>ShadCN UI</strong> as the base component library, styled with <strong>TailwindCSS</strong>.<br>
A custom color palette is applied across the project to match the Terrasense identity.</p>
<h3>Color Palette</h3>

Name | Hex | Usage Example
-- | -- | --
Light Gray | #E1E2E4 | Backgrounds, subtle UI areas
Brown | #783121 | Buttons, headers, accents
Green | #39883E | Success states, highlights
Yellow | #EFCF46 | Alerts, highlights, focus


<p>These colors are defined in your <strong>Tailwind config</strong> under <code inline="">tailwind.config.ts</code> so they can be referenced in ShadCN components.</p>
<pre><code class="language-ts">// tailwind.config.ts
module.exports = {
  theme: {
    extend: {
      colors: {
        grayLight: "#E1E2E4",
        brown: "#783121",
        green: "#39883E",
        yellow: "#EFCF46",
      },
    },
  },
};
</code></pre>
<hr>
<h2>🖼 ShadCN UI Usage</h2>
<p>ShadCN UI provides reusable components such as:</p>
<ul>
<li>
<p><strong>Forms</strong> (inputs, textareas, dropdowns, date pickers)</p>
</li>
<li>
<p><strong>Navigation</strong> (sidebar, navbar, tabs)</p>
</li>
<li>
<p><strong>Feedback</strong> (alerts, toasts, spinners)</p>
</li>
<li>
<p><strong>Data Display</strong> (cards, tables, charts integration)</p>
</li>
</ul>
<h3>Example: Button with Custom Colors</h3>
<pre><code class="language-tsx">import { Button } from "@/components/ui/button";

export function Example() {
  return (
    &lt;Button className="bg-green text-white hover:bg-brown"&gt;
      Save Changes
    &lt;/Button&gt;
  );
}
</code></pre>
<h3>Example: Card with Dashboard Styling</h3>
<pre><code class="language-tsx">import { Card, CardHeader, CardContent } from "@/components/ui/card";

export function StatsCard() {
  return (
    &lt;Card className="bg-grayLight border-brown"&gt;
      &lt;CardHeader&gt;
        &lt;h2 className="text-brown font-bold"&gt;Soil Health&lt;/h2&gt;
      &lt;/CardHeader&gt;
      &lt;CardContent&gt;
        &lt;p className="text-green"&gt;Optimal&lt;/p&gt;
      &lt;/CardContent&gt;
    &lt;/Card&gt;
  );
}
</code></pre>
<hr>
<h2>📂 Project Structure</h2>
<pre><code>app/
 ├── admin/
 │    ├── dashboard/       # Farm overview
 │    ├── equipment/       # Manage equipment
 │    ├── field/           # Field and crop management
 │    ├── financial/       # Revenue &amp; expense tracking
 │    ├── harvest-plan/    # Harvest scheduling
 │    ├── pest-disease/    # Pest &amp; disease logging
 │    ├── settings/        # User/system configuration
 │    ├── soil-analysis/   # Soil health &amp; nutrients
 │    ├── soil-crop/       # Soil-crop relation
 │    ├── water-usage/     # Irrigation &amp; usage tracking
 │    ├── weather-forecast/# Forecast &amp; alerts
 │    ├── page.tsx
 │    └── layout.tsx
components/
 ├── dashboard/   # Stats, graphs, quick insights
 ├── equipment/   # Equipment forms &amp; lists
 ├── field/       # Field mapping, crop layouts
 ├── finance/     # Finance tables &amp; reports
 ├── pestdisease/ # Pest logging, detection results
 ├── soil/        # Soil-crop visuals
 ├── soil-anay/   # Nutrient graphs, soil charts
 ├── waterusage/  # Irrigation charts &amp; logs
 ├── ui/          # ShadCN UI wrappers (buttons, cards, modals)
 └── Sidebar.tsx  # Main navigation sidebar
</code></pre>
<hr>
<h2>📑 Pages (<code inline="">app/admin</code>)</h2>
<p>Each folder inside <code inline="">/app/admin</code> corresponds to a route and is built using <strong>ShadCN UI components</strong> from <code inline="">/components</code>.</p>
<h3><strong>Dashboard</strong> (<code inline="">/admin/dashboard</code>)</h3>
<ul>
<li>
<p>Overview of farm data with charts and stats.</p>
</li>
<li>
<p>Key metrics: soil health, water usage, pest alerts.</p>
</li>
<li>
<p>Components: <code inline="">components/dashboard/*</code></p>
</li>
</ul>
<h3><strong>Equipment</strong> (<code inline="">/admin/equipment</code>)</h3>
<ul>
<li>
<p>Manage and track machinery usage.</p>
</li>
<li>
<p>Features: add, edit, and view equipment history.</p>
</li>
<li>
<p>Components: <code inline="">components/equipment/*</code></p>
</li>
</ul>
<h3><strong>Field</strong> (<code inline="">/admin/field</code>)</h3>
<ul>
<li>
<p>Manage fields, plots, and crop layouts.</p>
</li>
<li>
<p>Features: field mapping, soil-crop integration.</p>
</li>
<li>
<p>Components: <code inline="">components/field/*</code></p>
</li>
</ul>
<h3><strong>Financial</strong> (<code inline="">/admin/financial</code>)</h3>
<ul>
<li>
<p>Track revenue, expenses, and budgeting.</p>
</li>
<li>
<p>Features: financial reports and data visualizations.</p>
</li>
<li>
<p>Components: <code inline="">components/finance/*</code></p>
</li>
</ul>
<h3><strong>Harvest Plan</strong> (<code inline="">/admin/harvest-plan</code>)</h3>
<ul>
<li>
<p>Schedule and optimize harvest cycles.</p>
</li>
<li>
<p>Predict yield using soil and weather data.</p>
</li>
<li>
<p>Components: shared <code inline="">ui/*</code> + field elements.</p>
</li>
</ul>
<h3><strong>Pest &amp; Disease</strong> (<code inline="">/admin/pest-disease</code>)</h3>
<ul>
<li>
<p>Log and track pest or disease cases.</p>
</li>
<li>
<p>AI-driven detection and treatment suggestions.</p>
</li>
<li>
<p>Components: <code inline="">components/pestdisease/*</code></p>
</li>
</ul>
<h3><strong>Settings</strong> (<code inline="">/admin/settings</code>)</h3>
<ul>
<li>
<p>Manage user and system configuration.</p>
</li>
<li>
<p>Features: profile, notifications, integrations.</p>
</li>
<li>
<p>Components: shared <code inline="">ui/*</code></p>
</li>
</ul>
<h3><strong>Soil Analysis</strong> (<code inline="">/admin/soil-analysis</code>)</h3>
<ul>
<li>
<p>Analyze soil health and nutrients.</p>
</li>
<li>
<p>Visualize soil nutrient levels.</p>
</li>
<li>
<p>Components: <code inline="">components/soil-anay/*</code></p>
</li>
</ul>
<h3><strong>Soil Crop</strong> (<code inline="">/admin/soil-crop</code>)</h3>
<ul>
<li>
<p>Link soil data with crop growth predictions.</p>
</li>
<li>
<p>Generate crop-specific recommendations.</p>
</li>
<li>
<p>Components: <code inline="">components/soil/*</code></p>
</li>
</ul>
<h3><strong>Water Usage</strong> (<code inline="">/admin/water-usage</code>)</h3>
<ul>
<li>
<p>Track irrigation and water consumption.</p>
</li>
<li>
<p>Visual analytics for water usage.</p>
</li>
<li>
<p>Components: <code inline="">components/waterusage/*</code></p>
</li>
</ul>
<h3><strong>Weather Forecast</strong> (<code inline="">/admin/weather-forecast</code>)</h3>
<ul>
<li>
<p>Display real-time weather conditions.</p>
</li>
<li>
<p>Forecasts and alerts for farm planning.</p>
</li>
<li>
<p>Components: shared <code inline="">ui/*</code></p>
</li>
</ul>
<hr>
<h2>🧩 Components (<code inline="">/components</code>)</h2>
<ul>
<li>
<p><strong>dashboard/</strong> → Statistic cards, charts, summary panels.</p>
</li>
<li>
<p><strong>equipment/</strong> → Equipment forms, tables, and modals.</p>
</li>
<li>
<p><strong>field/</strong> → Field maps, layout components.</p>
</li>
<li>
<p><strong>finance/</strong> → Finance tables, charts, reports.</p>
</li>
<li>
<p><strong>pestdisease/</strong> → Pest logs, detection visualizations.</p>
</li>
<li>
<p><strong>soil/</strong> → Soil-crop recommendations and visuals.</p>
</li>
<li>
<p><strong>soil-anay/</strong> → Soil analysis charts and nutrient graphs.</p>
</li>
<li>
<p><strong>waterusage/</strong> → Irrigation tracking components.</p>
</li>
<li>
<p><strong>ui/</strong> → Base ShadCN UI components (buttons, inputs, modals).</p>
</li>
<li>
<p><strong>Sidebar.tsx</strong> → Sidebar navigation for the admin dashboard.</p>
</li>
</ul>
<hr>
<h2>✅ Summary</h2>
<ul>
<li>
<p><strong>ShadCN UI</strong> is the foundation for all UI elements.</p>
</li>
<li>
<p><strong>Custom colors</strong> (<code inline="">#E1E2E4</code>, <code inline="">#783121</code>, <code inline="">#39883E</code>, <code inline="">#EFCF46</code>) are applied via TailwindCSS for consistent branding.</p>
</li>
<li>
<p>Pages under <code inline="">app/admin</code> use modular <strong>components</strong> from <code inline="">/components</code>.</p>
</li>
<li>
<p>The structure ensures <strong>scalability</strong> and <strong>reusability</strong> across the project.</p>
</li>
</ul>
<hr></body></html><!--EndFragment-->
</body>
</html>