After you create a component, you need to import it to the page.

Here is an example to import a component:
``` javascript
// import component
import ComponentName from "../components/component-name";

export default function index(){
return(
<SafeAreaView>

// Other codes here ...

<ComponentName parameter1={value} parameter2={value2}>

</SafeAreaView>
);
}
```