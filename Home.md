<h2>Welcome to the WebBoard wiki!</h2>

The goal of this wiki is to give an in depth decision of what goes on both client and server side on each different page. This main page will contain the current and planned features, and links to the other pages.

Pages/Files:
<ul>
<li>Index
<li>Admin
<ul>
 <li>editAnnouncements
 <li>deleteAnnouncements
 <li>searchEvents
 </ul>
<li>Create Event
<li>Account Settings
<li>Organizations


Current Features:

Client Side:
<ol>
<li>Create/edit student accounts and organization accounts. Organization accounts can be approved by admin, but nothing changes.
<li>Organizations can add/remove events, must be approved by admin.
<li>Student accounts can add/remove private events that only they see.
<li>Students can "follow" events, which just adds them to another filter.
<li>Admins can post announcements, they can be either plain text or a link and show based on date.
<li>Students can "follow" organizations, which adds them to another filter on their calendar and to the student's profile page.
<li>Upcoming events section on the calendar page shows the next 5 events that are on the calendar.
<li>Some scaling on mobile
</ol>

Server Side:
<ol>
<li>Session management with PHP.
<li>Basic form validation with html5 and jquery.validation plugin. PHP also for checking if a user actually has an account. Only fully works in Chrome, since html5 dates aren't supported by IE or FF.
<li>Most form processing is done on the page it's submitted from, discounting the admin page.
</ol>

Planned Features:
Client Side:
<ol>
<li>Ability for organizations to edit events.
<li>Email notifications for followed organizations and events
<li>Some kind of actual billboard functionality, like the ability too add flier images or something with drag and dropping stuff on the board.
<li>Finish adding functionality to announcements, such as modal pop-ups.
<li>Have stuff scale down better on Mobile
<li>Date picker with jquery, so it works on non-chrome browsers.
</ol>
Server Side:
<ol>
<li>Code clean up, with more organization. Focus on files specifically for php processing instead of having each page have the same stuff.
<li>More form processing at all levels, like disallowed words on events and organizations. Also have it work on non-Chrome broswers.
<li>Encrpyted passwords in database.
<li>Organization approval functionality
<li>More efficient admin page
<ol>