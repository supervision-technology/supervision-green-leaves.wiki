# Description

The home page consists of relevant dashboard (or other view set by URL) of currently logged in user. 

# Methodology

Create routing mechanism using URL property of relevant user role.

# Technical Information

* **m_user_role** table has **home_page_url** `(VARCHAR)` property
* in route config 

                        .when("/home", {
                            redirectTo: userRole.homePageUrl
                        })
