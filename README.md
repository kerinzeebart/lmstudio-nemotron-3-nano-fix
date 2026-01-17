# LM Studio Nemotron-3-Nano Jinja Template Fix

## Problem
The nvidia/nemotron-3-nano model in LM Studio fails with the error:
```
Error rendering prompt with jinja template: "Cannot apply filter "string" to type: NullValue"
```

This occurs when message content fields are null or undefined, causing the Jinja template's `| string` filter to fail.

## Solution
Add `| default('', true)` filter before `| string` filter to safely handle null values.

## Fixed Locations

### 1. render_extra_keys macro (Line 7)
**Before:**
```jinja
{{-'\n<' ~ json_key ~ '>' ~ (json_dict[json_key] | string) ~ '</' ~ json_key ~ '>' }}
```

**After:**
```jinja
{{-'\n<' ~ json_key ~ '>' ~ (json_dict[json_key] | default('', true) | string) ~ '</' ~ json_key ~ '>' }}
```

### 2. User/System message handler
**Before:**
```jinja
{%- set content = message.content | string %}
```

**After:**
```jinja
{%- set content = message.content | default('', true) | string %}
```

### 3. Tool message handler
**Before:**
```jinja
{{- message.content }}
```

**After:**
```jinja
{{- message.content | default('', true) }}
```

### 4. Default message handler
**Before:**
```jinja
{{- '<|im_start|>' + message.role + '\n' + message.content + '<|im_end|>\n' }}
```

**After:**
```jinja
{{- '<|im_start|>' + message.role + '\n' + (message.content | default('', true)) + '<|im_end|>\n' }}
```

## How to Apply

1. Navigate to: `C:\Users\<username>\.lmstudio\.internal\user-concrete-model-default-config\nvidia\`
2. Open `nemotron-3-nano.json`
3. Apply the fixes to the `jinjaPromptTemplate.template` field
4. Reload the model in LM Studio

## File Location
```
C:\Users\<username>\.lmstudio\.internal\user-concrete-model-default-config\nvidia\nemotron-3-nano.json
```

## Testing
Test the fix using curl:
```bash
curl http://localhost:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nvidia/nemotron-3-nano",
    "messages": [
        {
            "role": "system",
            "content": "Always answer in rhymes. Today is Thursday"
        },
        {
            "role": "user",
            "content": "What day is it today?"
        }
    ],
    "temperature": 0.7,
    "max_tokens": -1,
    "stream": false
}'
```

## Credits
Fix developed for KARIANA LOCAL opencore LMSTUDIO integration.

## Related
- LM Studio: https://lmstudio.ai/
- Model: nvidia/nemotron-3-nano
