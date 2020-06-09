This error occurs most commonly in the following two scenarios:

## 1. DOM Tampering

You've got some Javascript on your frontend that is altering elements with Motion data attributes, like `data-motion-state` or `data-motion-key`.

Solution: Refrain from tampering with Motion DOM elements in your JS.

## 2. Revision Changes

After the revision changes, which happens most commonly during deployment.

Motion component information is signed using a secret and the current revision of your Rails app for two reasons:

1. To ensure that nobody can muck with your internal data on the page and have it reflected server-side.
1. To ensure that the frontend is communicating with a consistent server-side revision of your component class.

When the revision changes (e.g. during deploy of a new version of your app), you must expire pages with live components on them. This is the same principle as loading new code for your frontend after a new deploy - this will usually mean a page refresh. Motion components will not be able to communicate with the backend over ActionCable if the revision is incorrect.

The good news is that Motion is built such that your application can gracefully degrade - Motion components are ultimately just regular HTML!