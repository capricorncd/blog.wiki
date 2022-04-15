Create any file with extension `.d.ts` in your project and just extend the button interface in the JSX namespace. I'm using this for creating amp pages with React.

```ts
declare namespace JSX {
    interface ExtendedButton
        extends React.DetailedHTMLProps<
            React.ButtonHTMLAttributes<HTMLButtonElement>,
            HTMLButtonElement
        > {
        customAttribute?: string;
    }

    interface IntrinsicElements {
        button: ExtendedButton;
    }
}
```

https://stackoverflow.com/questions/54869777/react-typescript-adding-custom-attribute


Those who switched to TypeScript may experience problems with non-standard JSX/HTML props/attributes. React's type definition file (`@types/react/index.d.ts`) only includes standard HTML and React elements and props/attributes.

Consider, for example, that you need to allow the banana prop of type string on the `<img>` element. In TypeScript+JSX, the `<img>` element uses the `React.ImgHTMLAttributes<T>` interface declared in `@types/react/index.d.ts` as follows:

```ts
declare namespace React {
    //...
    interface ImgHTMLAttributes<T> extends HTMLAttributes<T> {
        alt?: string;
        crossOrigin?: "anonymous" | "use-credentials" | "";
        decoding?: "async" | "auto" | "sync";
        height?: number | string;
        // ...
    }
    //...
}
```

To allow the custom HTML attribute, add the `banana?: string;` member to the `React.ImgHTMLAttributes<T>` interface:

```ts
// Inside your types.d.ts
namespace React {
    interface ImgHTMLAttributes<T> {
        banana?: string;
    }
}
```

https://www.eckher.com/c/21g53gqg1g