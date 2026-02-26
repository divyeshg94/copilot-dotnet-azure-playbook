# Demo Application UI Automation Guidelines

## Overview
This document outlines the UI automation strategies, tools, and best practices for the Demo application, 

## Testing Strategy

### Testing Configuration

### Data-testid Strategy
Always Use `data-testid` attributes for reliable element selection:

```html
<!-- Component Template -->
<button data-testid="submit-training-btn" 
        (click)="onSubmit()" 
        [disabled]="isLoading">
  Submit Training
</button>

<div data-testid="training-list" class="training-container">
  <div data-testid="training-item-{{training.id}}" 
       *ngFor="let training of trainings">
    {{training.title}}
  </div>
</div>
```

### Locator Hierarchy
1. **data-testid** (preferred)
2. **id** attribute
3. **class** names (stable ones only)
4. **aria-label** or **aria-labelledby**
5. **text content** (as last resort)
