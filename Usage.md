### Creating input components

```typescript
import { InputComponentType, withValidation } from "@nthity/validation";

const Input = withValidation<InputComponentType<string>>((props) => {
  const { className = "", componentId, value, onChange } = props;
  const { valid, css, messages } = useValidationState(componentId);
  return (
    <div className={className}>
      <div className={valid ? "" : css}>
        <input value={value} onChange={(e) => onChange(e.target.value)} />
      </div>
    </div>
  );
}, "InputDisplayName");
```