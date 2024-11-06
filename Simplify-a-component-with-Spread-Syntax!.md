### Before
properties look messy because of the repetition of words...
```javascript
const InputFieldWelcome = ({ placeholder, keyboardType, isSecured = false, value, setValue }) => {
  return (
    <TextInput
      style={styles.input}
      placeholder={placeholder}
      placeholderTextColor="gray"
      keyboardType={keyboardType}
      secureTextEntry={isSecured}
      value={value}
      onChangeText={setValue}
    />
  );
};
```

### After
(props) and {...props} enable to apply the property directly!
```javascript
const InputFieldWelcome = (props) => {
    return (
      <TextInput
        style={styles.input}
        placeholderTextColor="gray"
        {...props}
      />
    );
};

// styles
const styles = StyleSheet.create({
  input: {
    height: 40,
    margin: 10,
    borderColor: "gray",
    borderRadius: 50,
    borderWidth: 1,
    padding: 10,
    backgroundColor: "white",
    maxWidth: 250,
    width: "50%",
  },
});

export default InputFieldWelcome;
```

### Example
Notice you can set properties of TextInput in the component.
```javascript
<InputFieldWelcome
    placeholder="Email"
    keyboardType="email-address"
    value={email}
    onChangeText={setEmail}
/>
```