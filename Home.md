Welcome to `shopeatlocal`, an online marketplace that connects food producers with buyers. The project is spearheaded and maintained by [Cultivate Local Food Connections](https://cultivatefoodconnections.org/), with the vision of reducing the distance between farms and the tables where we eat.

The project was originally developed by [Antefix Consulting](https://www.antefix-consulting.com) for the Iowa Food Foundation (IFF) and the Iowa Food Cooperative (IFC). Since then the project has been open-sourced; it is now maintained by Neonjelly Studio ([@holcz](https://github.com/holcz) and [@akoshochrein](https://github.com/akoshochrein)).

Please visit the real [shopeatlocal](https://github.com/foodfoundation/shopeatlocal) repository to contribute.


# Tech stack

`shopeatlocal` is an MVC app, developed with [Node](https://nodejs.org/en/) and [Express](https://expressjs.com/). JavaScript is the only language used, with small amounts of [lodash](https://lodash.com/) on the server side.

HTML is generated on the server with [Handlebars](https://handlebarsjs.com/). Pages are styled with [Bootstrap](https://getbootstrap.com/) and some custom CSS. Very little scripting is done on the client side, and that typically uses [jQuery](https://jquery.com/). AJAX is used only in special cases, such as shopping cart updates.

# Folder structure

The `shopeatlocal` project folder contains the usual Node configuration files. It also contains `index.js` (the entry point for the app) plus other JavaScript files implementing functionality that is used in more than one controller.

The project folder contains these subfolders:

- `Extra`: This folder is for development use. It contains third-party documentation, plus files (like `503.html`) that are manually deployed outside the `shopeatlocal` project folder or (like `Cfg.js_example`) that require modification before use. It is not referenced by the app.

- `Favicon`: This folder contains `favicon.ico`, plus more specialized icon files used by Android, iOS, and other platforms.

- `Lay`: This folder contains Handlebars layout files.

- `Page`: This folder contains subfolders that correspond (in many cases) with the `shopeatlocal` navigation bar entries. These subfolders contain controllers and view template files that implement those pages, and the pages they link to. Controller and template filenames usually match the name of the page within the URL. Where these files are used to implement more than one page (for instance `add-member-transaction` and `add-producer-transaction`), they are instead named the way identifiers are named within the code (`AddTransact.js` and `AddTransact.hbs`).

- `Svc`: This folder contains controllers that handle AJAX requests.

- `Rsc`: This folder contains view templates or other data that is loaded at run time, without being part of the usual page hierarchy.

- `Secret`: This folder is for development use; it is not referenced by the app, and it is excluded from Git. It can be used to store alternative `Cfg.js` versions, SSH keys, or other files containing sensitive data.

- `Static`: This folder contains client-side JavaScript files, CSS files, icons, images, sound files, and other developer-generated files that are served statically to the client. For cache-busting purposes, some files (`main-XX.css`, `main-XX.js`, and `filt-product-XX.js`) have numeric suffixes (represented here with `XX`) that should be incremented when their content changes.

- `StoreDoc`: This folder is not stored in Git. It contains invoices and other generated documents. These files can contain sensitive data, so (unlike the files in `StoreImg`) they are served to authenticated users by Express, not NGINX.

- `StoreImg`: This folder is not stored in Git. It contains user-generated images, particularly producer and product images. These files do not require authentication, so they are served by NGINX.

# Programming conventions

## Naming conventions

Most identifiers start with one or more lowercase letters. These describe the scope of a variable, or a special property of the referent:

`g`:
Exported objects (obtained with `require`) are prefixed with `g` to show that they are shared between modules.

`a`:
Function parameters are prefixed with `a`.

`o`:
Local variables are prefixed with `o`.

`w`:
`async` functions are prefixed with `w`, to show that they return promises, and (usually) should be invoked with `await`.

`t`:
Custom types are prefixed with `t`.

`z`:
Name collisions can be avoided by prefixing with `z`, which has no fixed meaning.

Some Handlebars elements are also prefixed:

`h`:
Custom view helpers are prefixed with `h`.

`p`:
Partial templates are prefixed with `p`.

One or more 'root' words follow the prefixes. These use Pascal case, with longer words abbreviated. If a word is abbreviated once, it is abbreviated always, and always in the same way. To avoid confusion, neither 'producer' nor 'product' is abbreviated. When multiple words are included, the most general or basic of those words (often a noun) comes first. Qualifiers (often adjectives or adverbs) follow that word:

```js
pIDsBlock
```

This makes like objects easier to compare, since they begin with the same word.

Functions are often named with a verb and a (grammatical) object. When this done, the verb (followed by any verb-specific qualifiers) comes first, then an underscore, then the object (followed by its own qualifiers) targeted by the verb:

```js
wDeliv_ItPriceFix
```

Boolean variables typically begin with `Ck`. Date/time variables begin with `When`.

Field names are sometimes suffixed with the table name when they are likely to be confused with fields in joined tables:

```js
NameLoc
```

This rule was not followed consistently, however.

When there are both web and on-site versions of some element (shopper invoices, for instance) their names are often suffixed with `Web` and `Onsite` (`InvcShopperWeb` and `InvcShopperOnsite`). For brevity, some web elements (`QtyOffer`) do _not_ have this suffix. It will usually be obvious from the context that web sales are involved.

## Other conventions

Optional function parameters are declared at the end of the parameter list. Database connection objects (used to perform operations within a transaction) are optional in some functions, and required in others, so they may appear at the end or the beginning of the parameter list.

# Database

`shopeatlocal` uses mysql as it's database. We recommend using version 8.4 or 9.0.

When writing queries, especially `UPDATE` and `DELETE`, be sure their effects are limited to the correct (often the current) cycle. It is very easy to forget this.

If the database password changes, it must be updated in `Cfg.js`.

## Installation

In your `Cfg.js` file, simply set up the `Db` object:

```js
export const Db = {
  host: "localhost",
  port: 3306,
  user: "root",
  password: "",
  insecureAuth: true,
  database: "shopeatlocal",
};
```

Naturally, with adequate configuration, you should be able to run `shopeatlocal` with non-root users as well.

## Database API

`shopeatlocal` uses [node-mysql2](https://github.com/sidorares/node-mysql2) to send SQL to the database. This package parameterizes queries (thus guarding against SQL injection), it supports named parameter placeholders, it automatically prepares queries, and it supports `async`/`await`.

However, for reasons outlined in `wExecPrep_ConnBase`, I found it necessary to wrap _mysql2_ in a custom API, defined in `Db.js`. That module exports a database connection object named `Conn`, which contains `wExec` and `wExecPrep` functions that run SQL queries:

```js
const gDb = require("./Db");

async function wDtlsZone(aIDZone) {
  const oSQL = "SELECT * FROM DtlZone WHERE IDZone = :IDZone";
  const oParams = {
    IDZone: aIDZone
  };
  const [oRows] = await gDb.Conn.wExecPrep(oSQL, oParams);
  return oRows;
}
```

The module also exports a function `wConnNew` that creates new connection objects, which can be used to implement transactions:

```js
const oConn = await gDb.wConnNew();
await oConn.wTransact();
try {
  let oSQL = "DELETE FROM DtlZone WHERE IDZone = :IDZone";
  const oParams = {
    IDZone: aIDZone
  };
  await oConn.wExecPrep(oSQL, oParams);

  oSQL = "DELETE FROM Zone WHERE IDZone = :IDZone";
  await oConn.wExecPrep(oSQL, oParams);

  await oConn.wCommit();
}
catch (aErr) {
  await oConn.wRollback();
  throw aErr;
}
finally {
  oConn.Release();
}
```

`Db.js` also defines objects like `CdsReg`, which associate data with various field enumerations defined in the database, plus numerous query functions like `wMembFromID`, which are used throughout the app.

## Views

I would have used views to simplify many queries, but only MERGE views are said to produce acceptable performance, and MySQL does not allow MERGE views to use `SELECT` subqueries, `GROUP BY`, or `HAVING`:

- [When to use views in MySQL?](https://dba.stackexchange.com/a/16376)

- [Optimizing Derived Tables, View References, and Common Table Expressions with Merging or Materialization](https://dev.mysql.com/doc/refman/8.0/en/derived-table-optimization.html)

Views with those elements have their 'algorithm' set to UNDEFINED, then they are processed as TEMPTABLE views, which are backed by unindexed temporary files. In my tests, queries that `JOIN` one such view take two to four times as long to execute.

## Stored procedures

`shopeatlocal` automatically out-of-stocks shopper orders when a producer sets the 'offer' quantity for some product below the 'promised' quantity. It also re-stocks orders if the producer later increases the offer quantity. It would have been nice to implement this kind of logic with a stored procedure. However:

- SQL is terrible as a procedural language;

- Stored procedures are difficult to debug;

- Many such processes include non-database operations (like sending messages to out-of-stocked shoppers) that would be difficult to integrate with the procedure.

Because this logic is implemented in the app, there is a lot of traffic between the app and the database, and the performance of these operations is greatly affected by the speed of the database connection. As a result, the app runs very quickly when deployed to the server, but when I run it locally (while still connecting to the remote database) pages like Producer Inventory are very slow. I am content with that, especially for the first release.

I did create two stored procedures (`ItCard_Add` and `ItCart_Upd`) that contain significant business logic. Those should perhaps be moved to JavaScript.

## Triggers

At one point, I used a number of triggers to compile and store summary data, such as account balances. Having done that, I added the `CkDisabTrig` field to `StApp` so that triggers could include a check that would allow them to be globally disabled:

```sql
Proc: BEGIN
  DECLARE oCkDisabTrig TINYINT;
  SELECT CkDisabTrig FROM StApp INTO oCkDisabTrig;
  IF (oCkDisabTrig = 1) THEN
    LEAVE Proc;
  END IF;

  ...
END
```

I thought this would be useful during migration or maintenance. There is now only one trigger in the database, however, so it can be removed.

# Models

I didn't bother to define model types or classes. In this app, those would often be page-specific, and I see little reason (when using JavaScript) to wrap module-specific data in classes. Where there is an opportunity to reuse a model class (to represent a product, for instance) I also worried that a general-purpose model large enough to meet all needs would be noticeably slower than page-specific datasets (I no longer worry about that, however).

Instead, model data is stored in 'plain' objects and object arrays, these generated directly by _mysql2_, and often by queries that are implemented in (and therefore specific to) the controller module.

As a result, I found it difficult at times to know what fields were offered by a given dataset, especially in shared functions like those within `Util.js`. I think it might make sense to define 'interfaces' of a sort, like those found in C# or Java, or some other metadata that would allow a function to verify that the dataset it receives contains the expected fields (without manually checking each one).

I still see no reason to define database operations within a model class. This app is too heterogeneous, and the controller modules already encapsulate most such operations.

## Data structuring

Most records form a master-detail relationship with records in one or more other tables; a given cart record, for instance, is referenced by a number of cart item records, and these items are said to be 'contained' by that cart.

Unfortunately, this hierarchical relationship is represented by a 'flat' dataset when a query joins the detail and master records. Instead of a master object that contains a collection of detail objects, a homogenous array of records is returned, with master fields repeated in detail records that share a common parent.

An explicitly hierarchical relationship of objects and containers is more useful, and the Handlebars `#each` operator requires it. For this reason, many controllers convert flat datasets to object hierarchies, a process I called (somewhat lamely) _structuring_.

Often this structuring is accomplished manually, with a loop. In this example, a flat dataset `oRows` containing joined category and subcategory fields:

| IDCat | NameCat    | IDSubcat | NameSubcat |
| ----- | ---------- | -------- | ---------- |
| 10    | Fruit      | 101      | Apples     |
| 10    | Fruit      | 102      | Pears      |
| 20    | Vegetables | 201      | Tomatoes   |
| 20    | Vegetables | 202      | Onions     |
| 20    | Vegetables | 203      | Carrots    |

is structured into an array `oCats` of category records:

```js
const oCats = [];
let oCatLast = null;
for (const oRow of oRows) {
  // Add category element:
  if (!oCatLast || (oRow.IDCat !== oCatLast.IDCat)) {
    oCatLast = {
      IDCat: oRow.IDCat,
      NameCat: oRow.NameCat,
      Subcats: []
    };
    oCats.push(oCatLast);
  }

  // Add subcategory element:
  const oSubcat = {
    IDSubcat: oRow.IDSubcat,
    NameSubcat: oRow.NameSubcat
  };
  oCatLast.Subcats.push(oSubcat);
}
```

Each `oCats` record now contains properties `IDCat` and `NameCat`, plus the new `Subcats` array. Each `Subcats` record contains `IDSubcat` and `NameSubcat`:

```js
[
  {
    IDCat: 10,
    NameCat: 'Fruit',
    Subcats: [
      { IDSubcat: 101, NameSubcat: 'Apples' },
      { IDSubcat: 102, NameSubcat: 'Pears' }
    ]
  },
  {
    IDCat: 20,
    NameCat: 'Vegetables',
    Subcats: [
      { IDSubcat: 201, NameSubcat: 'Tomatoes' },
      { IDSubcat: 202, NameSubcat: 'Onions' },
      { IDSubcat: 203, NameSubcat: 'Carrots' }
    ]
  }
]
```

Sometimes these loops also aggregate detail data within master records.

Simple structuring can also be performed with the `Struct` function within `Util.js`:

```js
const oSpecs = [
  {
    Props: ["IDCat", "NameCat"],
    NameKey: "IDCat",
    NameChild: "Subcats"
  },
  {
    Props: ["IDSubcat", "NameSubcat"]
  }
];
const oCats = gUtil.Struct(oRows, oSpecs);
```

A similar problem arises within forms that accept multiple copies of the same entity. Consider the Producer Inventory page, which allows many varieties to be updated simultaneously. Each variety has a `QtyOffer` field, yet form input names must be unique, so Producer Inventory must suffix every `QtyOffer` field name with a variety ID. It is especially frustrating to receive this flat data from the form, because (as explained above) Handlebars requires structured data to generate the form. The `Roll` function in `Form.js` converts flat form data into an object hierarchy, somewhat like `Struct`.

# Views

## Page design

### Controls

Buttons are generally placed in the lower-right corner of the page or dialog. 'OK' buttons are placed to the right of 'Cancel'. Other buttons representing the primary or expected action (such as 'Login') are also placed to the right of 'Cancel'. Dangerous buttons like 'Reset' or 'Delete' are left-aligned to avoid accidental clicks; sometimes 'safe' but secondary buttons are left-aligned too.

Primary action buttons are styled with Bootstrap's `btn-primary` class. Dangerous buttons are styled with `btn-danger`, while other buttons are styled `btn-secondary`.

Sometimes actions or content are unavailable to the user, because of timing or because the user lacks the necessary privileges. There are many ways to manage a control (typically a button or link) that represents unavailable functionality. Unfortunately, all have significant drawbacks:

- The control can be hidden. This can be confusing for the user, especially when links are hidden; if they do not already know the functionality is unavailable, and if they are unsure about where the link normally appears, the user may waste time looking for it. This can be especially frustrating if they are following written instructions or receiving help over the phone. On the other hand, hiding controls can help users by limiting the number of options on the page. Also, it is conventional for buttons to appear or disappear as the state of a page or dialog changes;

- The control can be displayed and enabled, and a message can be shown when it is clicked to explain why the functionality is unavailable. Note that this usually requires no extra development work; an availability or privilege check is often necessary within the action (typically a page controller) because that availability could change while the original page was being viewed. This is a good solution, but enabling the control misleadingly implies that it is usable;

- The control can be displayed but disabled, and a nearby label can explain why the functionality is unavailable. This is visually noisy, and some explanations may be too long to fit;

- The control can be displayed but disabled, and a popup can explain the reason when the user mouses over it. This is another good solution, but the user has no way of knowing that a popup will appear when they mouse over the control, so they will not necessarily see it.

Many of these strategies are used somewhere in `shopeatlocal`; the exact choice depends on the context and the sophistication of the page's user (whether shopper, producer, or staff). The disabled/popup strategy should be used more, however.

### Messages

Some error or status messages are displayed with dialogs, but most are flashes. Dialogs are more noticeable, they allow more formatting, and specialized click handlers can be assigned to their buttons, but they are also more work, and Bootstrap does not allow dialogs to be nested.

### Responsive design

Many `shopeatlocal` pages are responsive, but not all; it's hard to imagine why (or how) various accounting reports would be displayed on a phone. It is also difficult to make HTML tables meaningfully responsive, yet tables are much easier to implement and more space-efficient than grid layouts.

In like manner, some pages are styled in a way that supports printing, but not all. When it is necessary that a page be responsive and printable, it is best to implement the mobile output with a separate, dedicated layout, while combining the print output with the full-size or desktop layout. The Bootstrap print customizations I defined in `main-XX.css` (particularly the `col` classes) often allow the desktop layout to print successfully with no modification. Print pages have very low resolution, so unwanted mobile styles will be selected if the print layout is combined with the mobile layout.

Some pages do not follow this pattern. I tested a range of layout strategies during this project, and I did not always apply the lessons I learned later to pages I implemented earlier. As a result, there is much opportunity to refactor layouts, Handlebar view helpers, and Bootstrap customizations. It is relatively difficult to test this app, however, so that may or may not be worthwhile.

## Favicons

The favicons were produced with [RealFaviconGenerator](https://realfavicongenerator.net/). This creates `favicon.ico`, plus `browserconfig.xml`, `site.webmanifest`, `safari-pinned-tab.svg`, and a range of PNG files that now litter the `Favicon` folder.

## Art

Most icons were obtained from [Font Awesome](https://fontawesome.com/), one exception being the product icon (the carrot) which I adapted from the IFC logo. Antefix Consulting purchased a Font Awesome subscription that allows IFF to continue to use the icons I selected, but it does not allow me to share the entire icon library. Font Awesome is very affordable, and the icons are mostly good, so it would be worthwhile for IFF to subscribe at least once.

The `shopeatlocal` home page is the only one that uses stock art. I downloaded that image from [Unsplash](https://unsplash.com/).

## Handlebars

When view data must be converted or formatted in order to work with some HTML element (as when a Date instance is converted to an ISO 8601 string before being assigned to the `value` of a date/time `input`), that conversion should be performed in the view itself, with a helper. That decreases coupling between the view and the controller, and it makes it easier to return user input to the form after a validation failure.

### Form control partials

Some partial views have names that begin with `pCtlsForm`. These contain controls that are embedded within forms. The `form` element itself is not included in these partials. When using them:

1. The CSRF token should be defined in the containing form, not within the partial. Sometimes more than one control partial is included in the same form, and `csurf` fails if two tokens are provided, even if they match;

2. For similar reasons, the `submit` button should be defined in the containing form, not the partial.

This does not apply to every partial that contains a form; only to those that contain form controls without also containing the `form` element.

### Compiled partials

Handlebars has been frustrating and difficult to use. One problem is that ordinary Handlebars views assume that the context data is hierarchical (with 'higher' levels being targeted by `#with` or `#each`) yet that same hierarchy is not allowed when partials are passed to `compile`, which we use to serve page content after AJAX requests.

For example, the `pRowTblVtyShop` partial needs `CredUser` to determine whether the '+1' button should be displayed. However, directly referencing `@root` within the partial prevents it from being used with `compile`, as there is apparently no way to specify a 'root' context when invoking a compiled view function.

Eventually, I chose to copy the necessary root properties into the top-level context for the compiled view, even though they would not ordinarily be found there. In the partials, I used `hCkOr` to check both levels:

```js
(hCkOr @root.CredUser CredUser)
```

Later, I created the `hPropCurrOrRoot` helper which does this automatically:

```js
(hPropCurrOrRoot "CredUser")
```

## Bootstrap

I customized Bootstrap by overriding styles in `main-XX.css`. It is also possible (and doubtless better) to customize Bootstrap itself, but the Bootstrap build process was less than obvious, so I skipped that.

I've made liberal use of Bootstrap's margin and padding classes. There are cases where a few changes to `main-XX.css` could replace many of those class invocations, but I doubt it's worth the trouble to do that.

Bootstrap's `d-none` class uses `!important`, which does not work well with jQuery's `show` and `hide` methods, so `removeClass("d-none")` and `addClass("d-none")` are used instead.

## Disabling form fields

It is often necessary to disable specific form fields, sometimes in response to complex criteria. To solve this problem, I implemented a very simple form field 'disablement' system.

The system starts with a function called `FldsDisab`, which is defined in the form controller module. The function may receive whatever parameters it needs to make disablement decisions. It returns an object with zero or more properties, these having names that correspond to field names in the form:

```js
function FldsDisab(aResp) {
  const oFlds = {};

  if (aResp.locals.CkSelImperUserSelf)
    oFlds.CdStaff = { Msg: "You cannot change your own staff status." };

  if (!aResp.locals.CredUser.CkStaffMgr())
    oFlds.CdStaff = { Msg: "Only IFC managers can change the staff status." };

  return oFlds;
}
```

A field is disabled simply by referencing it in the returned object. A disablement reason can be provided by assigning an object with a `Msg` property, or an empty object can be assigned if no reason is needed. If the returned `FldsDisab` object contains no properties (or if the property names do not correspond to actual fields) no fields will be disabled.

In the GET controller, the `FldsDisab` object is assigned to a `locals` property called `FldsDisab`:

```js
aResp.locals.FldsDisab = FldsDisab(aResp);
```

Then, in the view template, the field can be selectively disabled with the `hAttrFldDisab` view helper:

```html
<select name="CdStaff" value="{{CdStaff}}" {{hAttrFldDisab "CdStaff"}}
  class="custom-select col-md">
  ...
</select>
<div class="col-md">
  {{hDivMsgFldDisab "CdStaff"}}
</div>
```

`hAttrFldDisab` can be invoked with a simple field name (as above) or with a 'base' name and suffix combination. When record IDs are used as suffixes, this allows specific fields in repeated form lines (produced with `#each`) to be targeted.

If a disablement reason is expected, it can be placed in the view by passing the field name to `hMsgFldDisab` or `hDivMsgFldDisab`.

Within the POST controller, the same `FldsDisab` object can be used to ignore fields when validating and storing user input:

```js
const oFldsDisab = FldsDisab(aResp);
await gForm.wExec(aReq.body, oFlds, oFldsDisab);
```

This ensures that the disabled fields are not written to the database with the `wIns` or `wUpd` functions in `Form.js`, even if the form HTML was modified on the client side.

## Form validation

Form validation is a complex challenge that recurs throughout the app. `shopeatlocal` validates form input on the server. Client-side validation is preferred by some developers, but:

- Some type of validation _must_ be performed on the server, since attackers can bypass client validation by submitting form content directly. Also, server-side validation can be performed within a transaction, which allows many race conditions to be detected and reported with the same mechanism used for other validation problems;

- Some validation questions require input from the database, which is faster and easier to obtain on the server;

- Client-side validation produces heavier pages, especially when validation is shared with the server. Custom validation modules must be shared, modules used by _those_ modules must be shared, third-party libraries must be included, _et cetera_.

The `Form.js` module implements a very flexible server-side validation system that is used in most `shopeatlocal` forms. The system is documented within that module. Its features include:

- A library of 'converters' that use `shopeatlocal` naming conventions to sanitize and convert fields automatically from strings (which all form inputs return) to more appropriate types, plus options to define custom converters for specific forms, or bypass conversion altogether;

- A library of 'validators' that also use naming conventions to check common form fields, plus the option to define page-specific validators;

- Options to require input for certain fields;

- A standardized way to return user-friendly validation failure messages, plus view helpers that style invalid fields or display those messages;

- Utility functions `wIns` and `wUpd` that automatically write validated form data to the database, plus options that 'route' different values in a single form to different tables. The validation system implicitly whitelists form fields, so attackers cannot write to other fields by adding unexpected form inputs;

- Utility functions that facilitate 'structured' form processing. The `Unroll` function validates a range of form inputs that together represent a single field in multiple database records. The `Roll` function converts this multiplexed field data into structured data that can be written to the database or returned to the page after a validation failure. See [Data structuring](#data-structuring) for a discussion of 'flat' versus 'structured' data.

## PDF output

For PDF rendering we are using [PDFKit](https://github.com/foliojs/pdfkit).

# AJAX

The web and on-site carts are the only part of the app that use AJAX. It would have been easier to implement that functionality with the regular MVC flow; the content could have been embedded in every page, and displayed on request in a dialog, much like now. I rejected that idea because:

- Cart changes would have required a page refresh. That could be slow for some users, and the Product Search page flickers very noticeably on refresh even in Chrome;

- The refresh would have caused incomplete form entries in the underlying page to be lost.

The AJAX implementation presented some challenges, however. Among other things:

- A range of elements must be updated with each cart change. These include the Cart dialog itself, the Cart button label, and the 'available' count for the item variety. These could have been updated by running Handlebars on the client, but that framework is worthless without custom view handlers, and it would have been a nuisance to share those (and the functions they reference) with the client. Instead, I opted to render updated content on the server, and return that HTML with the AJAX response;

- It was difficult to get the correct data to Handlebars partials when they are compiled separately, as Handlebars assumes a hierarchical context structure that does not exist when the partials are used with `compile`. See [Compiled Partials](#compiled-partials) for more on this;

- Signaling the 'busy' status during the operation was surprisingly tedious;

- Different validation and form-processing routines were required;

- Flash message display is difficult when the operation originates in a dialog.

AJAX controllers are implemented in modules within the `Svc` folder. These process AJAX requests and return 'response' objects in JSON. The content of the response object varies by request; common properties include:

- `Flashes`: An array of strings, each element containing flash message HTML that renders a status or error message relevant to the request. The `Upd_Page` function in `main-XX.js` adds the HTML to a flash message container in the client page;

- `ElsUpd`: An object that can be used to _replace_ elements in the client page. The properties in this objects have names that are CSS selectors, and string values that are HTML, generated typically with compiled Handlebar views. `Upd_Page` replaces the selected elements with the associated HTML;

- `ElsAppd`: An object that can be used to _append_ elements in the client page. The properties in this objects are also named with CSS selectors, and have string values that contain HTML. `Upd_Page` appends the associated HTML to the selected elements;

Other, page-specific properties may also be added to the response. Empty response objects are returned (with an appropriate status code) if the request produced an error.

# Concurrency

Promises are used extensively in this app. The developer must have a good understanding of promises, and of `async`/`await` in particular.

JavaScript and Node use cooperative multitasking. This simplifies the concurrency problem because no function can be interrupted unless it yields control (more accurately, returns a promise to its caller) with `await`. In this app, `await` is used very frequently, particularly for database operations. This raises the possibility that a multi-query controller will send inconsistent data to the view, because another task modified the database between one query and another. Even worse, the controller could establish a precondition when it begins, only to have that precondition change before the controller ends.

The fix for these problems is to wrap query sequences in transactions. When I first wrote the app, I assumed that InnoDB used something like [two-phase locking](https://en.wikipedia.org/wiki/Two-phase_locking) ('2PL') to maintain isolation and consistency. In that system, records are locked automatically when accessed within a transaction, and explicit locking is seldom required. In fact, I used no explicit locks (`FOR SHARE` or `FOR UPDATE`) and the app ran in production for ten weeks with no obvious concurrency issues.

However, I discovered recently that InnoDB actually uses something like [MVCC](https://en.wikipedia.org/wiki/Multiversion_concurrency_control). In particular, when the isolation level is `REPEATABLE READ`, `SELECT` statements produce [consistent non-locking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html) that draw their content from temporary 'snapshots' of the data. This maintains consistency _within_ the transaction, but it does _not_ produce the same external consistency guarantees that locking would provide.

For example, Producer Inventory updates are not allowed after the producer has checked-in, so that controller uses `SELECT... FROM InvcProducerWeb` to determine whether a check-in has occurred. If 2PL were used, `SELECT` would also share-lock the selected record. When combined with InnoDB's [gap locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-next-key-locking.html), the lock would prevent the producer from checking-in while the Producer Inventory transaction is active.

In MVCC, `SELECT... FROM InvcProducerWeb` creates and draws results from an `InvcProducerWeb` snapshot, which persists for the length of the transaction. This allows the Producer Inventory transaction to produce the same results it would have produced if there were no check-in, _but without actually blocking the check-in_. That is faster than the 2PL solution, but it does not meet the `shopeatlocal` design requirements.

For this reason, it is necessary to lock records explicitly at the start of some transactions with `FOR SHARE` or `FOR UPDATE`. In most cases, I have prefixed the names of record-locking functions with `Lock`.

Record locks can produce deadlocks. I've tried to lock tables in a consistent order, but that is not always possible. Though the original implementation did not lock, it ran for months without concurrency errors, so I assume real contention is not common in production, and deadlocks should be rare. These aren't truly 'exceptional' in any event, so I modified the '500' page to display a less alarming message that prompts the user to retry their operation.

Record locks are more likely to produce delays. In particular, the Producer Inventory page exclusively locks all the producer's products and varieties, along with any associated `ItCart` records. Unfortunately, this blocks the product search, plus every cart query (and thus every page request) for members who have the producer's items in their carts. There are ways to address this, but they all seem like a lot of work. Although Producer Inventory updates are very slow when `shopeatlocal` is local and the database is remote, even producers with hundreds of products (such as the IFC producer account) can be updated in perhaps a second on the production server, so this problem can be ignored for now.

Incidentally, the slowness produced by combining a local `shopeatlocal` instance with a remote database can be useful when checking for concurrency problems. Breakpoints can also be used to pause transactions. I was never able to produce concurrency issues when using the test server.

Note that all the queries in a transaction must use the same database connection object; any that do not will be processed outside the transaction. Unfortunately, it is very easy to use the wrong connection by mistake, especially when so many `Db.js` functions accept optional connection object parameters. In retrospect, it would be better to require a connection parameter when calling every query function; this would also allow the connection to be placed at the beginning of all parameter lists, instead of sometimes at the beginning (for functions that always require a connection) and sometimes at the end (for functions that make the connection optional). This would require a lot of testing, but I think it is worth doing.

Also, though joined records are locked when the containing query specifies `FOR SHARE` or `FOR UPDATE`, records selected within a subquery are [not](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html) locked automatically, even though they affect the scope of the `SELECT` much the way joins do. For this reason, the lock must be repeated in the subquery:

```sql
SELECT Vty.QtyOffer, IFNULL(zItCartVty.QtyProm, 0) AS QtyProm
FROM Vty
LEFT JOIN (
  SELECT Vty.IDVty, SUM(ItCart.QtyProm) AS QtyProm
  FROM Vty
  JOIN ItCart USING (IDVty)
  JOIN Cart USING (IDCart)
  JOIN StApp USING (IDCyc)
  GROUP BY Vty.IDVty
  FOR UPDATE
) AS zItCartVty USING (IDVty)
WHERE IDVty = :IDVty
FOR UPDATE
```

## Cycle phases and events

The shopping cycle is divided into a number of _phases_, and these determine whether certain actions (such as shopping, producer delivery, or shopper checkout) are allowed. The phases are documented in the Cycle Events page, referenced in the Help section within Site Admin.

The cycle that contains the current time is known as the _current cycle_; the cycle following is the _next cycle_. The phase timing for these and other cycles is determined by records in the `Cyc` table. This table must contain current and next cycle records when `shopeatlocal` starts. It can also contain any number of records for cycles that have passed. However, it cannot contain any records that _follow_ the single next cycle. `shopeatlocal` adds a new next cycle record automatically when the current cycle ends; the phase start and end values in the new next cycle are set to equal those in the old next cycle, plus the length of the old next cycle.

The market's logical position within the cycle history is defined by the `IDCyc` field in the `StApp` table, plus the `CdPhaseCyc` field, which records the last completed cycle event.

When a request is received, `shopeatlocal` compares the current time against the cycle phase times, then processes cycle events and advances `CdPhaseCyc` in sequence until the market's logical cycle position catches up with the correct calendar position, as defined by the clock and the `Cyc` table. This process is performed by the `wWarePhaseIFCOM` middleware. Again, cycle events are processed in response to _requests_, not timers. This simplifies testing and debugging, and it implicitly retries failed cycle event transactions, but it means that cycle events can (and typically will) occur some time _after_ the times in the `Cyc` table. All the middleware that follows `wWarePhaseIFCOM` can assume, however, that `shopeatlocal` has caught up with the `Cyc` times, and the relevant events have been processed. The exact timing of each event is recorded in the `EvtApp` table, along with other 'interesting' application events.

`wWarePhaseIFCOM` also adds cycle data to the `locals` property in the response object, so that views can respond to cycle timing. These include:

- `StApp`: The content of the `StApp` record;

- `CycCurr`: The content of the current `Cyc` record;

- `CycNext`: The content of the next `Cyc` record;

- `CycPrev`: The content of the previous `Cyc` record, or `null` if there is no previous cycle.

A range of phase times and flags are also added. These include the following, with _PHASE_ replaced by _Shop_, _Deliv_, and _Pickup_ to represent shopping, delivery, and pickup window properties:

- `WhenStartPHASENext`: The beginning of window _PHASE_ in this cycle, if it has not ended, or in the next, if it has;

- `WhenEndPHASENext`: The end of window _PHASE_ in this cycle, if it has not ended, or in the next, if it has;

- `FlagBeforePHASE`: Set to `true` if _PHASE_ has not begun, or `undefined` if it has;

- `FlagPHASE`: Set to `true` if _PHASE_ is in progress, or `undefined` if it is not;

- `FlagAfterPHASE`: Set to `true` if _PHASE_ has ended, or `undefined` if it has not.

The cycle event handlers are defined in `EvtCyc.js`. Their effects are listed in the Cycle Events help page.

## Domain race conditions

In a traditional e-commerce app, each purchase takes place at a discrete point in time. Data affecting the purchase outcome (prices, sales tax and EBT flags, et cetera) may change over time, but they can be queried once at purchase time to produce a self-consistent set of calculations.

Unfortunately, IFC's business model does not permit this simple approach. Orders wait in shopper carts for up to a week, days pass before items are physically delivered, then a day or more passes before the purchase is finalized at pickup time. This segmented process is reflected in the `ItCart`, `ItDeliv`, and `ItPickup` tables, which represent the same cart data in different ways and at different times. Changing product properties or other data can create inconsistencies in the database or confuse the fulfillment process.

With this in mind, I compared stateful components in the app (particularly the database) against the shopping cycle to identify domain-level race conditions. These components stood out:

- `Site` table

This developer-editable table stores fee and tax settings that affect producer earnings and shopper charges. It should be safe to change these values during the cycle if the app is shut down. To avoid differences between orders in the same cycle, however, it may be best also to apply changes outside of the producer delivery and shopper pickup windows.

- `Loc` table

The `CkActiv` field in this table determines whether the location is active. To avoid confusion during fulfillment, changes to this field are deferred to the next cycle with `CkReqDeactiv`.

`CdTypeLoc` affects satellite and home delivery fees, and determines how location orders are fulfilled, since satellite pickup and home delivery require special handling. For these reasons, the field should not be allowed to change during pickup. It is not editable by staff.

- `Memb` table

`CdRegEBT` determines whether the member is eligible for EBT, so changes could produce inconsistencies in sales calculations. The web and on-site checkout processes query the table only once, however, and then reuse the data. Changes will cause printed copies of the **Shopper Summary** page to become obsolete, but that seems acceptable.

- `Subcat` table

`CkTaxSale` determines whether associated items are taxable, while `CkEBT` determines whether they are EBT-eligible. The web shopper checkout performs two `Subcat` joins, once with `ItPickup` and once with `ItCart`, so a `Subcat` change during a checkout could produce inconsistencies. An edit in the short time that separates these queries is unlikely, however, so I have added a check that compares the two totals, and requests that the user retry the checkout if they differ. The on-site checkout reads `Subcat` only once, so no inconsistency is possible.

`Subcat` can yet be edited _between_ checkouts, but that seems unobjectionable.

- `Product` table

`IDSubcat` associates the product with a subcategory, so a change here could affect the checkout processes much the way `Subcat` changes would. The same safeguards apply to the web checkout, however, and the on-site checkout reads this table only once.

`CdStor` defines the product's storage location. A change could send staff to the wrong areas during distribution, but such a change is probably manageable (and perhaps even necessary) and only staff can edit this field after the product is first created.

- `Vty` table

`CkInvtMgd` determines whether the variety's inventory is managed. This has significant effects: managed items are not allowed to bear shopper notes (which affects how they are labeled, and the way they are stored in `ItDeliv` and `ItPickup`) and they incur inventory fees on checkout. This must not be allowed to change between the start of shopping and the end of the pickup window. That covers most or all of the cycle, so changes to this field are deferred to the next cycle with `CkInvtMgdNext`.

`PriceNomWeb` gives the variety's web price. Producers are allowed to lower prices during the shopping window, but they cannot raise them. Changes could also cause trouble during delivery or pickup, first in the form of sales total inconsistencies (like `Subcat` and `Product`, above) and second because producer invoices display only one price for each variety. For these reasons, even price decreases are disallowed after shopping ends. The `PriceNomWebNext` field is provided to defer web price changes to the next cycle instead.

# Security

A range of security measures are used to protect `shopeatlocal` and its data:

- [Helmet](https://github.com/helmetjs/helmet) is used to set headers like `Strict-Transport-Security` and `Content-Security-Policy` to sensible values;

- Users are authenticated with [passport](http://www.passportjs.org/) and [passport-local](http://www.passportjs.org/packages/passport-local/);

- `shopeatlocal` passwords are hashed with [bcryptjs](https://github.com/dcodeIO/bcrypt.js). The legacy app hashed passwords with MD5, which is obsolete. Those hashes are stored in the database, converted automatically to _bcrypt_ the first time a user logs in, and then deleted;

- CSRF attacks are blocked with [csurf](https://expressjs.com/en/resources/middleware/csurf.html);

- SQL injection is avoided by parameterizing queries with [node-mysql2](https://github.com/sidorares/node-mysql2);

- XSS and HTML injection attacks are avoided by generating HTML with [Handlebars](https://handlebarsjs.com/), which HTML-encodes special characters (`&`, `<`, `>`, `\`, `"`, `'`, `` ` ``, and `=`) in model data by default;

As always, the app server and database server must be configured and managed with security in mind. The IFC installation uses NGINX as a reverse proxy. The proxy is configured to redirect all HTTP traffic to HTTPS, it performs [SSL offloading](https://en.wikipedia.org/wiki/TLS_termination_proxy), it disables [FLoC tracking](https://www.eff.org/deeplinks/2021/03/googles-floc-terrible-idea), and it limits requests to five per second (with twenty-request 'bursts') per IP address. SSL certificates are provided by [Let's Encrypt](https://letsencrypt.org/) and updated automatically by [Certbot](https://certbot.eff.org).

## Credential system

In `shopeatlocal`, the _user_ is the member who is logged-in. This person has various privileges that are defined by their membership, producer, and staff statuses.

`shopeatlocal` also allows staff to _impersonate_ other members. When this is done, many actions (such as viewing the Member page, or adding items to the web cart) target the impersonated account, rather than the staff member's. This greatly expands the staff's capabilities without requiring numerous staff-only pages (such as an 'edit shopper cart' page).

`shopeatlocal` also allows members to be _selected_. Unlike impersonation, selection is something the user does without necessarily realizing. For instance, when a staff member clicks the Fulfill Order button, they are implicitly selecting the member whose order data they wish to view. Like impersonation, this allows some pages to be reused; when a staff member clicks Shopper Invoices, they ordinarily see their own shopping activity, but if they click the same link within a member detail dialog, that member is selected, and the page displays the member's data instead. Note that other entities (products, transactions, locations, categories, et cetera) can be selected, but these do conflict with the user's identity, so they are not relevant here.

While staff privileges determine what actions a staff member is allowed to take, the `shopeatlocal` 'credential' system (it would have been better to call this the 'effective member' system, or something similar) determines whose data is targeted by the action. This target is known as the _effective member_. Note that impersonation and selection can be combined; it is possible to select one member while a different member is being impersonated. Each `shopeatlocal` function ultimately chooses the effective member for itself, though selection generally takes precedence over impersonation.

The credential system is largely implemented by the `wWareCred` middleware, which adds various properties to the `locals` object within the response. These include:

- `CredUser`: The 'credentials' of the user, these being a selection of fields from the `Memb` and `Producer` tables, plus account balances. This is the same object referenced by the `user` property within the request;

- `CredImper`: The credentials of the impersonated member, or `undefined` if no member is being impersonated;

- `CredSel`: The credentials of the selected member, or `undefined` if no member has been selected;

- `CredImperUser`: The impersonated member (if one is impersonated) or the user;

- `CkImperUserSelf`: Set to `true` if `CredImperUser` references the user;

- `CredSelImperUser`: The selected member (if one is selected) or the impersonated member (if one is impersonated) or the user;

- `CkSelImperUserSelf`: Set to `true` if `CredSelImperUser` references the user;

None of these properties are defined if no user is logged-in. More detail can be found in the User Credential Setup comments within `Ware.js`.

# Operations

## Installation

TODO: @holcz

## User Analytics

We use Google analytics to capture user navigation events and improve the product. Contact an administrator to inqure about access to the [analytics dashboard](https://analytics.google.com/analytics/web/#/p307021751/reports/reportinghub).

If we need to capture specific user events, we can look into custom [Events](https://support.google.com/analytics/answer/10085872#zippy=%2Cin-this-article)

## Maintenance

Various checks can be performed to ensure that the application is running correctly, with the specifics depending on the app server's setup. For the IFC server, these might include:

- **Check the Digital Ocean droplet control panel**, particularly the _CPU %_ and _Disk Usage_ graphs. It is also possible to [configure 'alerts'](https://docs.digitalocean.com/products/monitoring/how-to/set-up-alerts/) that will e-mail you if these values exceed certain limits;

- **Check the Digital Ocean database cluster control panel**, particularly the _CPU Usage_ and _Disk Usage_ graphs. To view these, open the Insights tab in the database cluster control panel, then set the 'Select object' dropdown to the first `shopeatlocal` entry, which represents the cluster as a whole. Alerts can also be configured for the database, but through a different interface; see the 'Manage alert policies' button on the Insights tab;

- **Check the content of the `FailLogin` table**, which records failed login attempts;

- **Check the NGINX standard output and error logs**, with:

```bash
sudo less /var/log/nginx/access.log
sudo less /var/log/nginx/error.log
```

- **Check the `shopeatlocal` status in _pm2_**, with:

```bash
pm2 status
```

- **Check the `shopeatlocal` standard output and error logs**. _Bash_ aliases have been configured for the user account; `tout` and `terr` will _tail_ the output and error logs, while `lout` and `lerr` display these with _less_;

- **Verify the remote backups**, which IFC stores at [rsync.net](https://www.rsync.net/). When logged-in to the user account, these can be listed with:

```bash
ssh USER@USER.rsync.net ls -Rl
```

after replacing _USER_ with the _rsync.net_ account name.

`shopeatlocal` can be restarted with:

```bash
pm2 restart IFCOM
```

The droplet can be restarted with:

```bash
shutdown -r now
```

### Logging

I added `Log` and `Err` functions to the request object. `Log` records messages in a format similar to the one `morgan` uses to display requests and responses; in particular, it adds the time and the IP address, plus the member ID, if the user is logged in.

`Err` logs an `Error` or string as usual, then it sends the first line of the message to `stdout` so it can be viewed in context, with the requests and responses.

`console.log` and `console.error` must be used where the request object is unavailable. Those functions also must continue to be used on the client.

### Maintenance page

On the IFC servers, I configured NGINX to display a simple 'service unavailable' page when `shopeatlocal` is down for maintenance. Within the project, the page is found here:

```bash
Extra/503.html
```

Though it is stored in the project, it is necessarily not part of the app. NGINX will display the page if it finds it at this location on the server:

```bash
/home/ifcom/down/503.html
```

Note that `down` is a sibling to the `app` folder, which corresponds to the project root.

I display or hide the maintenance page by changing the name of the folder that contains `503.html`. To hide the page:

```bash
mv down up
```

To display it again:

```bash
mv up down
```

# Custom pages

Some pages in `shopeatlocal` are implemented in different technologies. Here you can read about how to work and handle these pages.

# Reports App
A simple React application that utilizes [react-filterable-table](https://www.npmjs.com/package/react-filterable-table) to visualize a set of JSON data.

Initially built to visualize Producer data for the `shopeatlocal` application, but this app can be used to visualize any arbitrary JSON data as described in the above NPM package.

To simplify consumption of this application, it is designed to be bundled with `yarn build`, then deployed to a CDN to be consumed as a single Javascript module. The consuming application should pass the data to be visualized on window.ProducerData. (This can be improved by converting Producer Data as a top level React prop and exposing a render function which accepts those props)

# Development
`yarn install`
`yarn dev`

Mock data is already defined in the index.html. Feel free to change it for your development needs.

# Deployment

## How does shopeatlocal use the JS bundle?
When a user opens the *Reports* tab in IFCOM, a simple HTML page is served by `shopeatlocal`.

When we want to release changes to the Reports App, we must upload a new `index.js` to the Spaces CDN and the `shopeatlocal` app will collect the updated bundle.
## Auto Deploy via github Actions
This repository is setup with an Action to automatically bundle the app and upload it to the `ifcomassets` Space. If all is working properly, you should not have to do deployments manually.

It is helpful to generate bundles for testing however, so below is the process:

## Manual Deployment
Generate the bundle:
`yarn build`

The resulting bundles can be found in `dist/assets/`

Copy and Paste the resulting bundle files to Static folder in `shopeatlocal`. You can now reference the files locally!

# Miscellanea

## Dates and times

For date and time management, we are using [Luxon](https://moment.github.io/luxon/#/). The `Date` instances in the older code should be replaced at some point with Luxon `DateTime` instances.

When comparing a point in time against a time range (as when `NOW()` is compared against the `WhenStartShop` and `WhenEndShop` fields in the `Cyc` table), the 'start' field should be compared _inclusively_, while the 'end' should be compared _exclusively_. This allows the 'end' of one record to equal the 'start' of the next, which ensures that there are no gaps.

## Item weights

Item weights and weight quantities are represented in different ways in different tables, and it is easy to make mistakes when calculating estimated or actual sale amounts. Here is an overview of the weight and quantity fields in the database:

- `ItCart`: No weights are stored in this table. When items are first added to web carts, the actual weights cannot be known, but estimated weights can be derived from `Vty` and multiplied by `ItCart` quantities to produce the total estimated weight. At pickup time, sold weights are stored in `ItPickup`;

- `WgtLblOrdWeb`: This table includes no quantity field; every weight has an implicit unit quantity, so there is no need to multiply the `WgtPer` field. This produces one-to-one relationships between `WgtLblOrdWeb` records, inputs in the Edit Web Order Label Weights page, and specific labels in the Print Web Order Labels output;

- `ItDeliv`: This table includes `QtyProm`, `QtyTruant`, and `QtyDeliv` fields. These can store non-unit quantities when a fixed-price item is referenced, but they store unit quantities only for variable-price items, so there is no need to multiply the `WgtPer` field by any quantity. This produces a one-to-one relationship between `ItDeliv` records and the inputs in the Producer Check-in page;

- `ItPickup`: This table includes `QtyDeliv`, `QtyLost`, `QtyReject`, and `QtySold` fields, and (like `ItDeliv`) these can store non-unit fixed-price item quantities, but only unit variable-price quantities. There is no need to multiply the `WgtPer` field. This produces a one-to-one relationship between `ItPickup` records and the inputs in the Shopper Checkout page;

- `ItCartOnsitePend`: This table includes a `Qty` field, and (unlike most other tables) non-unit quantities _can_ be associated with variable-price items and their weights. For this reason, it is necessary to multiply `WgtPer` by `Qty` when calculating the total weight. This table also stores a zero (rather than `NULL`) in the `WgtPer` field when the item has a fixed price. These differences result from the table's composite `IDSess`/`IDVty`/`WgtPer` primary key;

- `ItCartOnsite`: This table includes a `Qty` field, but it does _not_ provide an item weight field; instead, the `WgtTtl` field gives the total for the entire record. For this reason, the weight should _not_ be multiplied by the quantity;

- `WgtItCartOnsite`: This table stores specific weights for variable-price items referenced in `ItCartOnsite`. It contains `WgtPer` and `Qty` fields, and (like `ItCartOnsitePend`) non-unit weight quantities _are_ allowed. For this reason, it is necessary to multiply `WgtPer` by `Qty` when calculating the total item weight.

## Rounding currency

To help producers understand their earnings, producer invoices display co-op fees for each variety sold. They also display the co-op fee for the entire invoice in the _Totals_ section. Because variety-level fees are rounded, this can produce an apparent discrepancy between the sum of the variety fees and the total.

Consider a co-op fee of 30%. If two varieties are both priced at $1.01, then the fee for each is $0.303. For display purposes, these are rounded to $0.30:

| Variety | Price | Qty sold | Co-op fees |
| ------- | ----- | -------- | ---------- |
| Apple   | $1.01 | 1        | $0.30      |
| Orange  | $1.01 | 1        | $0.30      |

Co-op fees actually derive from the invoice sales total, however. The total in this example is $2.02, which produces a fee total of $0.606. Where the variety fees rounded _down_, this value rounds _up_:

| Total      | Amount |
| ---------- | ------ |
| Sales      | $2.02  |
| Co-op fees | $0.61  |

The variety fees add up to $0.60, yet the fee total is $0.61.

Unfortunately, there no good fix for this problem. Displaying variety-level fees without rounding would be confusing, and there is no room to spare in the table. Adding the rounded variety-level fees to produce the fee total would be contrary to established practice, and would cause the fee total (at times) to be more or less than the expected percentage of the sales total. For want of a better solution, notes at the bottom of the invoices explain that the total fee value is correct.

This problem arises when a total-derived value (the co-op fee multiplied by the sales total) is divided and displayed at the detail level (the co-op fee multiplied by the variety sales). If sales tax were displayed in shopper invoices at the variety level, a similar problem would be seen.

A similar problem affects sale subtotals for variable-weight varieties. Two pricing strategies are possible:

- Each item weight can be multiplied by the price individually, then rounded, and then summed to produce the variety subtotal. This produces a subtotal that is equal to the sum of the individual prices, if the items were sold separately. We will call this _pricing by individual weight_;

- The item weights can be summed, then multiplied by the price, and then rounded. We will call this _pricing by group weight_.

These two methods can also produce different results. Individual-weight pricing may be better for on-site sales, because those items could someday be labeled with individual prices, and shoppers would expect the subtotal to equal their sum. Web shoppers are more likely to expect group-weight pricing, however, because they see a weight total when shopping, rather than individual weights.

Ultimately, there is not much reason to favor one over the other. Table and query structures can make one or the other much easier to calculate, however, so I am not going to worry too much about my choices. I will attempt simply to make the invoice variety lines consistent with the totals, so that no one asks about it.
