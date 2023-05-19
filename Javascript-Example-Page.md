# Documentation Test

## Component Loading Indicator

This code block demonstrates how to implement a loading indicator in a React component using the useEffect hook and the Next.js router object. The loading indicator is shown when a route change is in progress and is hidden once the route change is completed.

### Usage

To use the loading indicator in your React component, follow these steps:

1. Import the necessary dependencies:

`
import { useEffect, useState } from 'react';
import { useRouter } from 'next/router';
`

2. Implement the loading indicator code:

``
const MyComponent = () => {
  const router = useRouter();
  const [loaded, setLoaded] = useState(false);

  useEffect(() => {
    // Set 'loaded' state to true initially
    setLoaded(true);

    // Function to set 'loaded' state to false
    const setLoadedToFalse = () => {
      setLoaded(false);
    };

    // Function to set 'loaded' state to true
    const setLoadedToTrue = () => {
      setLoaded(true);
    };

    // Attach event listeners for route change events
    router.events.on('routeChangeStart', setLoadedToFalse);
    router.events.on('routeChangeComplete', setLoadedToTrue);

    // Clean up the event listeners on component unmount
    return () => {
      router.events.off('routeChangeStart', setLoadedToFalse);
      router.events.off('routeChangeComplete', setLoadedToTrue);
    };
  }, [router]);

  // Render loading indicator based on 'loaded' state
  return (
    <div>
      {loaded ? <p>Loading...</p> : <p>Content loaded.</p>}
      {/* Rest of the component's content */}
    </div>
  );
};
``

3. Use the MyComponent component in your application.

Explanation
The useEffect hook is used to handle the component's lifecycle events. In this case, it is used to set up event listeners for the routeChangeStart and routeChangeComplete events provided by Next.js's router object.

When the component is mounted, the setLoaded state is initially set to true, assuming that the content is loaded. Then, two functions, setLoadedToFalse and setLoadedToTrue, are defined to update the loaded state accordingly.

Next, the event listeners are attached using router.events.on(). The routeChangeStart event triggers the setLoadedToFalse function, indicating that a route change is in progress and the loading indicator should be shown. The routeChangeComplete event triggers the setLoadedToTrue function, indicating that the route change is completed and the loading indicator can be hidden.

Finally, a cleanup function is returned from the useEffect hook. This function is automatically called when the component is unmounted. It removes the event listeners using router.events.off() to avoid memory leaks.

In the component's render method, the loading indicator is displayed based on the loaded state. If loaded is true, the "Loading..." message is shown. Otherwise, the "Content loaded." message is displayed.


