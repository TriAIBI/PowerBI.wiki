# Power BI Multi-Report Governance & RLS Navigation Design Guide

**Author:** BI Engineering Team  
**Version:** 1.0  
**Date:** October 2025  

---

## 1. Purpose  
This guide defines standards and best practices for creating multi-page Power BI reports with consistent design, centralized navigation, and role-based security using Row-Level Security (RLS).

---

## 2. Objectives  
- Enforce corporate design consistency across all Power BI reports  
- Centralize user navigation via a Home Hub page  
- Implement page-level access control through RLS  
- Facilitate easier report development, maintenance, and scalability  

---

## 3. Design Architecture Overview  

### 3.1 Central Navigation Hub  
- Develop a main “Home” report page that acts as a navigation hub with buttons linking to detailed report pages.  
- Buttons’ visibility and navigation dynamically adjust based on the logged-in user’s role using RLS.

### 3.2 Row-Level Security (RLS) Integration  
- Create a mapping table linking user emails to roles and page permissions.  
- Use the `USERPRINCIPALNAME()` DAX function to identify the logged-in user.  
- Apply RLS roles and dynamic DAX measures to control page access and button visibility.

**Example Table - PageAccess:**

| Email               | Role   | Page       | CanAccess |
|---------------------|--------|------------|-----------|
| admin@company.com    | Admin  | Dashboard  | 1         |
| user@company.com     | Viewer | Dashboard  | 0         |

**Example DAX:**
CanOpenPage =
VAR user = USERPRINCIPALNAME()
VAR access = LOOKUPVALUE(PageAccess[CanAccess], PageAccess[Email], user)
RETURN IF(access = 1, 1, 0)

text

This measure is used for conditional button visibility and dynamic navigation behavior.

---

## 4. Visual and Layout Consistency  

### 4.1 Shared Power BI Theme (JSON)  
- Define a corporate Power BI Theme JSON to standardize fonts, colors, and visual styles across reports.  
- Store and share the theme file centrally.

### 4.2 Standard Template Reports (PBIT)  
- Use `.PBIT` template Power BI report files embedding branding, layouts, and navigation placeholders.  
- Use templates as starting points for consistency.

---

## 5. Page-Level Access Control  

- Maintain a “PageAccess” table mapping user emails to page permissions.  
- Use conditional formatting and bookmarks with RLS to enforce page-level access.  
- Validate with Power BI Desktop’s “View as Role” before publishing.

---

## 6. Implementation Steps  

1. Create and publish the corporate Power BI Theme JSON.  
2. Design and publish the Home Hub page with dynamic navigation buttons.  
3. Create and maintain the PageAccess data table.  
4. Develop DAX measures controlling button access based on current user.  
5. Define and apply RLS roles in the dataset.  
6. Thoroughly test access and UI for roles.  
7. Share template files with the team for consistent use.  
8. Maintain update logs and documentation.

---

## 7. Collaboration and Maintenance Recommendations  

- **Offline:** Use Word documents in SharePoint or document portals for formal documentation.  
- **Online:** Store this Markdown file in GitHub, Azure DevOps Wiki, Notion, or Confluence for collaboration.  
- Use version control and issue tracking for updates.

---

## 8. Suggested Folder Structure  

/PowerBI-Governance
|
├── templates/
├── templates/
│ ├── Hub_Template.pbit
│ └── Report_Template_SinglePage.pbit
│
├── themes/
│ └── Corporate_Theme_v1.json
│
├── documentation/
│ └── PowerBI_RLS_Navigation_Guide.md
│
└── access_rules/
└── PageAccess.csv

---

## 9. References  
- Microsoft Learn: Power BI Row-Level Security Best Practices  
- Official Power BI Documentation Templates  
- Community Patterns on Page-Level Security and Navigation  

---

### Sharing & Usage  

- Commit this file to your project repository for centralized access and update control.  
- Integrate with CI/CD pipelines or automation if desired.  
- Provide links to this document in team chat, Teams, or wiki portals for easy discovery.

---

Let me know if you want assistance with uploading or integrating this Markdown file into your collaboration platform.
