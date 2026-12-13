## the plan
So, here is the plan, we will try to create a portfolio sort of website. The ui for which, I have no idea about. Which brings me to the main goal. There is generally this trend that the portfolio websites are generally just simply static websites, everything on the bundled fe pages. I don't want to do that. What I want to do is that, to create a generic template sort of stuff on the ui, and then a generic backend service for the same, which can pull information from the database and show the information.
All in all, the essence is that, no changes should be required for a new position, a new project, etc, etc.. it should be as easy as adding a new piece of information, which will keep things updated. I think that makes senes. Now, is this overkill? Absolutely. Is it going to be expensive to maintain and operate? Absolutely. Do I not know it? I do. I want to do it anyway. Oh, and no ai assistance would be a good thing to learn I guess. 

---

### the design
- entities:
  - basic info - name, dob/yob (for age), phone number(s), email adress(es), location?, bio?, image(s?)?
  - education info - type/level (school, college, uni, etc?), name, location, start-month, end-month, grades, courses??
  - experience info - level (full-time, intern), job-title, start-month, end-month, description/points?
  - skills info - category-tag, skill-name, ratings (optional?)
  - acheivements - name, date/time, links?
  - projects info - title, duration, description, links, imaegs? 
- services: 
  - admin-page? to create/insert/update information
  - service per entity, I guess that could work
  - auth service of sorts? 
  - think think think
- controllers:
  - apis for these stuff I guess
  - maybe auth setups as well
