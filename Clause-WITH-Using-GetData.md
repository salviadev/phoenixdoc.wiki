## Definition

```typescript

interface IGetDataParameters {
    filter?: any;
    select?: string | string[];
    skip?: number;
    groupBy?: string | string[];
    having?: string | string[];
    limit?: number;
    sort?: string | string[];
    count?: boolean;
    entities?: {
       [key: string]: IGetDataParameters 
    },
    join?: (string | {
      entity: string;
      type?: 'expand' | 'inner' | 'left';
      alias?: string;
      condition?: {
         [localField: string]: string
      }
    })[]
}

public getData(entityName: string, 
  options?: {
    filter?: any;
    select?: string | string[];
    skip?: number;
    groupBy?: string | string[];
    having?: string | string[];
    limit?: number;
    sort?: string | string[];
    count?: boolean;
    join?: (string | {
      entity: string;
      type?: 'expand' | 'inner' | 'left';
      alias?: string;
    })[]
): Promise<{ value: any[]; count: number;}> 
```